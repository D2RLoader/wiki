---
title: Server Command Observers
description: Observe the commands that the server sends to a client.
published: true
date: '2026-12-07T00:57:58.547Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.547Z'
---

# Server Command Observers

A server command is one message of the game's own protocol that the host of a game sends to a game client, for example "a new room" or "the path of your player was wrong". The first byte of a command is its opcode (0 to 255). It goes the other way from a client command (see "Client Command Observers"). An observer is a callback that D2RLoader calls after the client handles a server command. Use it to log commands, to count them, or to find a host that sends bad data. An observer only watches. It cannot change a command, stop it, or change the game.

Register an observer with `observeServerCommands`. Give it the opcodes that you want, a callback, and optional `userData`. D2RLoader calls the callback only for those opcodes, so a plugin pays only for the commands it asked for.

```cpp
#include <D2RLPlugin/api.h>
#include <cstdio>
#include <cstring>

static const D2RL::NetworkService*                network;
static D2RL::Network::ServerCommandObserverHandle observer = D2RL::Network::InvalidServerCommandObserverHandle;

static void __cdecl OnServerCommand(const D2RL::PluginContext* context, const D2RL::Network::ServerCommandEvent* event, void*) noexcept {
	if (!D2RL::Network::HasServerCommandEventField(event, D2RL::Network::ServerCommandEventRequiredSize)) {
		return;
	}

	using D2RL::Network::ServerCommandFlags;
	char text[160] {};

	// D2RLoader refused this path correction because it had more than 50 points.
	if (D2RL::Network::HasServerCommandFlag(event->flags, ServerCommandFlags::Dropped)) {
		context->LogWarn("The host sent a path correction with more than 50 points. D2RLoader dropped it.");
		return;
	}

	// A layout is valid only for a command of its exact size. Copy the bytes
	// instead of casting the pointer, because they are not aligned.
	if (event->opcode == D2RL::ServerCommands::CorrectPathOpcode && event->size == D2RL::ServerCommands::CorrectPathCommandSize) {
		D2RL::ServerCommands::CorrectPathCommand command {};
		std::memcpy(&command, event->bytes, sizeof(command));
		std::snprintf(text, sizeof(text), "The host corrected the path: %u points, starting at tile %u,%u.", command.pointCount, command.start.x, command.start.y);
		context->LogInfo(text);
	}
}

D2RL_PLUGIN_EXPORT auto D2RLoaderLoadPlugin(const D2RL::PluginContext* context) noexcept -> bool {
	if (context->QueryService(&network) != D2RL::ServiceQueryResult::Success) {
		return false;
	}

	// An older D2RLoader has a smaller table without the server command functions.
	if (!D2RL::HasNetworkServiceField(network, D2RL::NetworkServiceUnobserveServerCommandsFieldEnd)) {
		return false;
	}

	using namespace D2RL::ServerCommands;
	const D2RL::Network::ServerCommandObserverRegistration registration {
		.structSize = D2RL::Network::ServerCommandObserverRegistrationSize,
		.opcodes    = MakeOpcodeMask(CorrectPathOpcode),
		.callback   = OnServerCommand,
	};
	return network->observeServerCommands(context, &registration, &observer) == D2RL::Network::Result::Success;
}
```

For a path of 3 points that starts at tile 100,200, the log line says "The host corrected the path: 3 points, starting at tile 100,200." The `server-commands` example is a complete plugin.

**Rules**

- **Only a client sees server commands.** A game that you host without a local player (a dedicated host) gives the observer no event. A local game has its client in the same process, so the observer sees the commands that the local player receives.
- **The callback runs on the game thread**, after the handler, in the order of the commands. D2RLoader calls the observers of one command in the order of registration, also across plugins.
- **Return quickly.** The client waits for your callback before it handles the next command. Do not wait for another thread, a lock that another thread may hold, a file, or the network. Queue longer work with `ThreadService` instead.
- **Treat the data as read-only and short-lived.** The event and `bytes` are valid only during the call. Copy what you need. Never write to `bytes`.
- **The flags say what happened.** An event has exactly one of these flags: `Handled` (the handler ran), `Dropped` (a D2RLoader handler refused the command with a check of its own, for example a path correction with more than 50 points, or a plugin wrapper stopped the command), and `Ignored` (D2RLoader did not run a handler, because the size of the command does not fit its opcode, or because a unit update names a unit type of 6 or more or is shorter than the bytes that the game reads to find the unit. The game ignores such a command.)
- **`owner` says who owns the handler**: `Native` (the game) or `D2RLoader`. A command for which the game has only an empty function also has the owner `Native`. The owner is `Plugin` when at least one plugin wrapper ran for the command (see "Server Command Wrappers").
- **There is no client ID, no result, and no player handle.** The host is always the sender. The handlers of the client return nothing. A command that acts on a unit has the ID of that unit in its bytes. Read it with a published layout.
- **Only game commands.** You can observe the opcodes `0x00` to `0xAE`. The system messages of the game (`0xAF` and above) and the private messages of D2RLoader are not observable. A mask that holds such an opcode returns `Result::InvalidArgument`. `ServerCommands::AllGameOpcodes()` is a mask of all game opcodes.
- **Limits.** One plugin may register 8 observers, and all plugins together 64. These limits are separate from the limits of the client command observers. A call over a limit returns `Result::LimitReached`.
- **Registering.** Any thread may call `observeServerCommands`. Do it while the plugin loads, or later. D2RLoader removes the observers of a plugin when the plugin unloads. Call `unobserveServerCommands` to remove one earlier. When it returns, the callback is not running and will not run again. It waits if another thread is inside the callback, so do not call it while you hold a lock that the callback also takes. A callback may remove its own observer.
- **Faults.** If a callback raises a structured exception, D2RLoader treats it like a fault in any other plugin callback. During a game, it creates a crash report. At other times, it marks the plugin as failed and stops calling it.
- **Check the table.** Use `HasNetworkServiceField` with `NetworkServiceUnobserveServerCommandsFieldEnd` before you call the observer functions. Older D2RLoader versions do not have them.

**When the event comes.** The observer runs after the handler and after the game has counted the command. Two groups of commands need a note:

- **Unit updates.** The commands `0x0C` to `0x10`, `0x17`, `0x24`, `0x4C`, `0x4D`, `0x67` to `0x6F`, `0x71`, and `0x72` change a unit (a player or a monster). The game does not apply them in the handler, which is an empty function. Before the handler runs, the game looks for the unit that the command names. If the unit exists, the game saves a copy of the command in the queue of the unit, and applies it later, when it updates the unit. So the event comes when the game queues the command, not when it applies it. The event has the flag `Handled`.
- **The heartbeat (`0x8F`).** Before the handler runs, D2RLoader writes the tick count of the client (a 32-bit number, in milliseconds) into the bytes 13 to 16, as the game does. The bytes in the event hold that number, not the number that the host sent.

**Published layouts.** `server_commands.h` has the layout of a command only when D2RLoader checked it in the game. All other commands arrive as raw bytes. A published layout is a contract and changes only with a new SDK release. Each layout has no padding, and numbers are little-endian.

| Opcode | Command | Layout |
|---|---|---|
| `0x15` | The host moves a unit to a tile in one jump | `WarpXYCommand` (11 bytes) |
| `0x2B` | The host corrects the path of the local player | `CorrectPathCommand` (206 bytes, up to 50 points) |
| `0x2C` | A unit plays a sound | `PlaySoundCommand` (8 bytes) |

The game calls the command `0x15` a warp. `unitType` and `unitId` name the unit, and `x` and `y` are the tile that it moves to. `flags` holds the bits `WarpXYRefreshLocalView` and `WarpXYMovePathTarget`. The client ignores the command when it has no such unit, or when the unit is on that tile already.

`pointCount` in `CorrectPathCommand` is one byte, so it can hold up to 255. Check it before you read `points[pointCount - 1]`. D2RLoader drops a command with a count above 50, and the event then has the flag `Dropped`.

`ServerCommands::MakeOpcodeMask(CorrectPathOpcode, PlaySoundOpcode)` builds a mask with the opcodes `0x2B` and `0x2C`. `SetOpcode`, `ClearOpcode`, and `HasOpcode` change or read a mask. They are the same functions as in `ClientCommands`.

