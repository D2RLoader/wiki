---
title: Client Command Observers
description: Observe the commands that a client sends to the server.
published: true
date: '2026-12-07T00:57:58.355Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.355Z'
---

# Client Command Observers

A client command is one message of the game's own protocol that a game client sends to the host to ask for an action, for example "drop 120 gold" or "spend a stat point". The first byte of a command is its opcode (0 to 255). An observer is a callback that D2RLoader calls after the host handles a command. Use it to log commands, count them, or find abuse. An observer only watches. It cannot change a command, its result, or the game.

Register an observer with `observeClientCommands`. Give it the opcodes that you want, a callback, and optional `userData`. D2RLoader calls the callback only for those opcodes, so a plugin pays only for the commands it asked for.

```cpp
#include <D2RLPlugin/api.h>
#include <cstdio>
#include <cstring>

static const D2RL::NetworkService*                network;
static D2RL::Network::ClientCommandObserverHandle observer = D2RL::Network::InvalidClientCommandObserverHandle;

static void __cdecl OnClientCommand(const D2RL::PluginContext* context, const D2RL::Network::ClientCommandEvent* event, void*) noexcept {
	if (!D2RL::Network::HasClientCommandEventField(event, D2RL::Network::ClientCommandEventRequiredSize)) {
		return;
	}

	using D2RL::Network::ClientCommandFlags;
	char text[160] {};

	// D2RLoader refused this command because of its own checks.
	if (D2RL::Network::HasClientCommandFlag(event->flags, ClientCommandFlags::Dropped)) {
		std::snprintf(text, sizeof(text), "Dropped client command 0x%02X from client %u (%u bytes).", event->opcode, event->clientId, event->size);
		context->LogWarn(text);
		return;
	}

	// A layout is valid only for a command of its exact size. Copy the bytes
	// instead of casting the pointer, because they are not aligned.
	if (event->opcode == D2RL::ClientCommands::DropGoldOpcode && event->size == D2RL::ClientCommands::DropGoldCommandSize) {
		D2RL::ClientCommands::DropGoldCommand command {};
		std::memcpy(&command, event->bytes, sizeof(command));
		std::snprintf(text, sizeof(text), "Client %u dropped %u of %u gold (host result %lld).", event->clientId, command.amount, command.claimedGold, static_cast<long long>(event->result));
		context->LogInfo(text);
	}
}

D2RL_PLUGIN_EXPORT auto D2RLoaderLoadPlugin(const D2RL::PluginContext* context) noexcept -> bool {
	if (context->QueryService(&network) != D2RL::ServiceQueryResult::Success) {
		return false;
	}

	// An older D2RLoader has a smaller table without the observer functions.
	if (!D2RL::HasNetworkServiceField(network, D2RL::NetworkServiceUnobserveClientCommandsFieldEnd)) {
		return false;
	}

	using namespace D2RL::ClientCommands;
	const D2RL::Network::ClientCommandObserverRegistration registration {
		.structSize = D2RL::Network::ClientCommandObserverRegistrationSize,
		.opcodes    = MakeOpcodeMask(StatChangeOpcode, DropGoldOpcode),
		.callback   = OnClientCommand,
	};
	return network->observeClientCommands(context, &registration, &observer) == D2RL::Network::Result::Success;
}
```

For a player with 500 gold who drops 120, the second log line says "Client 1 dropped 120 of 500 gold (host result 0)". The `client-commands` example is a complete plugin.

**Rules**

- **Only the host sees client commands.** A game that you join as a client gives the observer no event. A local game has its host in the same process, so the observer also sees the commands of the local player.
- **The callback runs on the game thread**, after the handler, and in the order of the commands. D2RLoader calls the observers of one command in the order of registration, also across plugins.
- **Return quickly.** The host waits for your callback before it handles the next command. Do not wait for another thread, a lock that another thread may hold, a file, or the network. Queue longer work with `ThreadService` instead.
- **Treat the data as read-only and short-lived.** The event and `bytes` are valid only during the call. Copy what you need. Never write to `bytes`.
- **The flags say what happened.** An event has exactly one of these flags: `Handled` (the handler ran), `Dropped` (D2RLoader refused the command with a check of its own, such as a wrong size), and `Ignored` (the host skipped the command because the player was dead, could not be interrupted, or had no player data). A game rule can still answer "no" to a handled command. For example, a gold drop with more gold than the player has gives `Handled` and `result` 1.
- **`owner` says who handled the command**: `Native` (the game) or `D2RLoader`.
- **`clientId` is the sender.** It is `InvalidClientCommandClientId` when the host knows no client for the command.
- **`player` is a handle for the sender's player** (SDK 1.4.1). It belongs to your plugin and works like the handle from `getPeerPlayer`: `ItemService` and `InventoryService` calls with it work during the callback. Do not keep it after the call. It is `InvalidPlayerHandle` when the command has no player (no handler, or no player data) or when D2RLoader cannot make a handle. An older D2RLoader sends a 40-byte event without this field. Check it first:

  ```cpp
  constexpr uint32_t playerEnd = offsetof(D2RL::Network::ClientCommandEvent, player) + sizeof(D2RL::PlayerHandle);
  if (D2RL::Network::HasClientCommandEventField(event, playerEnd) && event->player != D2RL::InvalidPlayerHandle) {
      // Use event->player here, for example with ItemService.
  }
  ```

- **Limits.** One plugin may register 8 observers, and all plugins together 64. A call over a limit returns `Result::LimitReached`.
- **Registering.** Any thread may call `observeClientCommands`. Do it while the plugin loads, or later. D2RLoader removes the observers of a plugin when the plugin unloads. Call `unobserveClientCommands` to remove one earlier. When it returns, the callback is not running and will not run again. It waits if another thread is inside the callback, so do not call it while you hold a lock that the callback also takes. A callback may remove its own observer.
- **Faults.** If a callback raises a structured exception, D2RLoader treats it like a fault in any other plugin callback. During a game, it creates a crash report. At other times, it marks the plugin as failed and stops calling it.
- **Check the table.** Use `HasNetworkServiceField` with `NetworkServiceUnobserveClientCommandsFieldEnd` before you call the observer functions. Older D2RLoader versions do not have them.

**Published layouts.** `client_commands.h` has the layout of a command only when D2RLoader checked it in the game. All other commands arrive as raw bytes. A published layout is a contract and changes only with a new SDK release. Each layout has no padding, and numbers are little-endian.

| Opcode | Command | Layout |
|---|---|---|
| `0x3A` | Spend free stat points | `StatChangeCommand` |
| `0x47` | Drop gold | `DropGoldCommand` |
| `0x61` | Share data of a player | `ClientShareCommandHeader` (the payload follows) |
| `0x62` | Request debug data | `DebugDataRequestCommand` |
| `0x63` | Act on the advanced stash | `AdvancedStashItemCommand` (25 bytes, 4 subcommands) |
| `0x65` | Turn a Chronicle reward cosmetic on or off | `SetChronicleCosmeticsCommand` |

`AdvancedStashItemCommand` has one layout for four actions. `subcommand` selects the action: `AdvancedStashMove` (an item goes in), `AdvancedStashTakeOne` and `AdvancedStashTakeMany` (items of a stack come out), and `AdvancedStashMoveAll` (all stacks move to another advanced stash). The meaning of `itemId`, `param0`, `param1`, and `param2` depends on the subcommand. The comment at the layout in `client_commands.h` gives it for each one.

`MakeOpcodeMask(StatChangeOpcode, DropGoldOpcode)` builds a mask with the opcodes `0x3A` and `0x47`. `SetOpcode`, `ClearOpcode`, and `HasOpcode` change or read a mask.

