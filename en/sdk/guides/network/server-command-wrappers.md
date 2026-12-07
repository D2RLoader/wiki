---
title: Server Command Wrappers
description: Wrap the client handling of server commands.
published: true
date: '2026-12-07T00:57:58.652Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.652Z'
---

# Server Command Wrappers

A wrapper is a callback that D2RLoader calls before a game client handles a server command. (A server command is one message that the host of a game sends to a game client. The section "Server Command Observers" explains it.) Use a wrapper when you must do more than watch: run code before the client handles a command, or stop the handler of a command. To only watch, use an observer.

**Warning: a stopped server command makes the client and the host disagree.** A server command keeps the client in step with the host. If a wrapper stops a command, the client does not do what the host told it to do, and the host does not know this. The serious cases are the commands that change items (the inventory of the client becomes wrong, and the host may refuse the next item action) and the commands that change the act or the level. Stop a command only when you fully understand what it does. A sound is a safe example, because it changes no state of the game.

Register a wrapper with `wrapServerCommand`. Give it one opcode and a callback. The callback gets a `ServerCommandRequest`. It can run the rest of the handling with `request->callNext(request)`, and it must return an outcome.

This plugin stops the sound with ID 27 and lets the client play every other sound:

```cpp
#include <D2RLPlugin/api.h>
#include <cstring>

static const D2RL::NetworkService*               network;
static D2RL::Network::ServerCommandWrapperHandle wrapper = D2RL::Network::InvalidServerCommandWrapperHandle;

static auto __cdecl OnPlaySound(const D2RL::PluginContext* context, const D2RL::Network::ServerCommandRequest* request, void*) noexcept -> D2RL::Network::ServerCommandOutcome {
	using D2RL::Network::ServerCommandOutcome;

	// A layout is valid only for a command of its exact size. Copy the bytes
	// instead of casting the pointer, because they are not aligned.
	if (request->size == D2RL::ServerCommands::PlaySoundCommandSize) {
		D2RL::ServerCommands::PlaySoundCommand command {};
		std::memcpy(&command, request->bytes, sizeof(command));

		if (command.soundId == 27) {
			context->LogInfo("Stopped the sound 27.");

			// callNext is not called, so the command stops here.
			return ServerCommandOutcome::Rejected;
		}
	}

	// Let the layers below handle the command.
	(void)request->callNext(request);
	return ServerCommandOutcome::PassThrough;
}

D2RL_PLUGIN_EXPORT auto D2RLoaderLoadPlugin(const D2RL::PluginContext* context) noexcept -> bool {
	if (context->QueryService(&network) != D2RL::ServiceQueryResult::Success) {
		return false;
	}

	// An older D2RLoader has a smaller table without the wrapper functions.
	if (!D2RL::HasNetworkServiceField(network, D2RL::NetworkServiceUnwrapServerCommandFieldEnd)) {
		return false;
	}

	const D2RL::Network::ServerCommandWrapperRegistration registration {
		.structSize = D2RL::Network::ServerCommandWrapperRegistrationSize,
		.opcode     = D2RL::ServerCommands::PlaySoundOpcode,
		.callback   = OnPlaySound,
		.userData   = nullptr,
	};
	return network->wrapServerCommand(context, &registration, &wrapper) == D2RL::Network::Result::Success;
}
```

When the host sends a sound command with sound ID 27, the client does not handle it, and the plugin log has one line. Every other sound reaches the client. The `server-command-wrapper` example is a complete plugin with two wrappers: one that logs and allows, and one that stops a command.

**The chain.** Several plugins may wrap the same opcode. For one opcode, the wrappers and the handler of the client form a chain of layers. The plugin that loads first is the outer layer: it sees the command first. The handler of D2RLoader or of the game is the last layer. It is called the base.

```text
wrapper of plugin A  ->  wrapper of plugin B  ->  handler of D2RLoader or the game
(loaded first)           (loaded second)          (the base)
```

`callNext` in the callback of plugin A runs the wrapper of plugin B. `callNext` in the callback of plugin B runs the base. The load order is the order in which D2RLoader loads the plugins. A mod can set it with `load_order` in the `[d2rloader.plugins]` section of its settings. A plugin cannot choose another place. A wrapper that you register later, after the game started, still takes the place of its plugin. For example, plugin A loads before plugin B. If plugin B registers first, and plugin A registers later, the wrapper of plugin A is still the outer layer.

Write each wrapper so that it works at any place in the chain:

- **Call `callNext` unless you mean to stop the command.** A command that stops in your layer (you return without `callNext`) never reaches the layers below you. The plugins below you do not see it, and the base handler does not run. Observers still get an event.
- **Do not depend on your place.** Another plugin may be above or below you.
- **Return quickly.** The client waits for your callback before it handles the next command. Do not wait for another thread, a lock that another thread may hold, a file, or the network.
- **Treat the data as read-only and short-lived.** The request and `bytes` are valid only during the call. Never write to `bytes`. You cannot change the command in this version. `callNext` takes no bytes.

**What a wrapper wraps.** A wrapper wraps only the call of the handler. The client does its other work for a command in the order that the game uses, and a wrapper cannot stop that work:

- **The size check.** A command with a size that does not fit its opcode never reaches a wrapper. The game ignores such a command.
- **Unit updates.** The commands `0x0C` to `0x10`, `0x17`, `0x24`, `0x4C`, `0x4D`, `0x67` to `0x6F`, `0x71`, and `0x72` change a unit. For these commands, the game saves a copy of the command in the queue of the unit BEFORE the wrappers run, and applies the copy later, when it updates the unit. The handler that the wrappers wrap is an empty function. So a wrapper on one of these opcodes sees the command, but it cannot stop the change of the unit.
- **The heartbeat (`0x8F`).** D2RLoader writes the tick count of the client into the bytes 13 to 16 before the wrappers run, as the game does.
- **The statistics.** The game counts every command, also a command that a wrapper stopped. It does this after the chain.
- **Opcode `0x2B`.** The base is a handler of D2RLoader. It drops a path correction with more than 50 points when the chain reaches it. A wrapper sees such a command first, so check `pointCount` before you read the points. If your wrapper calls `callNext`, the base drops the command and the game handler never runs.
- **System messages and private messages.** The system messages of the game (opcodes `0xAF` and above) and the private messages of D2RLoader do not reach a wrapper. `wrapServerCommand` returns `Result::InvalidArgument` for these opcodes.

**The request.** `ServerCommandRequest` has the `opcode`, the `size` and `bytes` of the command, a `player` handle, and `callNext`. There is no client ID, because the host is always the sender. The `player` handle is for the local player of the client. It works like the handle from `InventoryService` `getLocalPlayer`: use it only on the game thread, and do not keep it after the command. It is `InvalidPlayerHandle` when the client has no local player yet, or when D2RLoader cannot make a handle, so check it. Many commands are about other units, for example a monster. A command that names a unit has the ID of that unit in its bytes. Read it with a published layout. Check `structSize` before you read a field that a later version may add.

**`callNext`.** It runs the layer below yours and returns a number for that layer: 0 when the layer below did not refuse the command (the base always gives 0), and 1 when the layer below returned `Rejected`. A server command has no other result, because the handlers of the client return nothing.

- Call it at most once for each command. A second call does nothing and returns `Network::ServerCommandCallNextError` (the smallest `int64_t`). The layers below you do not run again.
- Call it only inside your callback and on the same thread. After the callback returns, `callNext` does nothing and returns `ServerCommandCallNextError`.

**Outcomes.** The callback returns an outcome. D2RLoader gives the layer above you a small number as the return value of its `callNext`.

| Outcome | The layer above you sees | Use it when |
|---|---|---|
| `Done` | 0 | Your plugin handled the command, or you have no more to say. |
| `Rejected` | 1 | You refuse the command. If you did not call `callNext`, the layers below did not run. |
| `PassThrough` | The result of your `callNext`, or 0 if you did not call it | You let the layers below handle the command. |

`PassThrough` without a call to `callNext` is the same as `Done`. D2RLoader does not write a warning for it. An outcome value that D2RLoader does not know is handled like `PassThrough`. A plugin cannot return a raw number.

**Observers and flags.** Observers run after the whole chain and after the game has counted the command. The `owner` of the event is `Plugin` when at least one wrapper ran. D2RLoader sets the flag `Dropped` when a wrapper returns `Rejected` without `callNext`, or when a D2RLoader handler drops the command. A command that the client ignores (a wrong size, or a unit update that the game cannot look up safely) does not reach the wrappers. Its event has the flag `Ignored`.

**The log.** When you add or remove a wrapper, D2RLoader writes one Info line with the chain of that opcode. For example: `Server command 0x2B: wrappers plugin-a -> plugin-b -> D2RLoader handler`. The base is `D2RLoader handler` or `native handler`. A command that a wrapper stops writes no line.

**Limits and results.**

- One plugin may have one wrapper for each opcode. A second call for the same opcode returns `Result::AlreadyRegistered`.
- One opcode may have 8 wrappers (`MaxServerCommandWrappersPerOpcode`). All plugins together may have 64 (`MaxServerCommandWrappers`). A call over a limit returns `Result::LimitReached`. These limits are separate from the limits of the client command wrappers. There are 175 game opcodes (`0x00` to `0xAE`), and all plugins together may have only 64 wrappers, so you cannot wrap every opcode. Wrap only the opcodes that you need.
- You can wrap the game opcodes `0x00` to `0xAE`. The opcodes `0xAF` and above return `Result::InvalidArgument`.
- A wrapper that you register while your plugin loads becomes active when the load finishes. A plugin that fails to load never has an active wrapper.

**Faults.** If a callback raises a structured exception, D2RLoader writes one error line and reports the plugin error as for any other plugin callback. During a game, that creates a crash report. At other times, it marks the plugin as failed and removes its wrappers. D2RLoader goes on with the layers below the failed layer, so the other plugins are not affected. If the plugin stays active, D2RLoader removes the wrapper after the third fault.

**Threads and lifetime.** The game thread of the client calls the callback. Any thread may call `wrapServerCommand` and `unwrapServerCommand`. D2RLoader removes the wrappers of a plugin when the plugin unloads. `unwrapServerCommand` removes one wrapper earlier. When it returns, the callback is not running and will not run again. It waits if another thread is inside the callback, so do not call it while you hold a lock that the callback also takes. A callback may remove its own wrapper. A command that is already running keeps its list of layers, except for a layer that was removed: D2RLoader does not call a removed layer again. A new wrapper starts with the next command.

**Only a client.** Only a client sees server commands. A game that you host without a local player (a dedicated host) gives the wrapper no call. A local game has its client in the same process, so the callback gets the commands that the local player receives.

**Check the table.** Use `HasNetworkServiceField` with `NetworkServiceUnwrapServerCommandFieldEnd` before you call the wrapper functions. Older D2RLoader versions do not have them.

