---
title: Client Command Wrappers
description: Wrap the server handling of client commands.
published: true
date: '2026-12-07T00:57:58.460Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.460Z'
---

# Client Command Wrappers

A wrapper is a callback that D2RLoader calls before the host handles a client command. (A client command is one message that a game client sends to the host. The section "Client Command Observers" explains it.) Use a wrapper when you must do more than watch: log a command and its result, refuse a command, or handle a command in your own plugin. To only watch, use an observer.

Register a wrapper with `wrapClientCommand`. Give it one opcode and a callback. The callback gets a `ClientCommandRequest`. It can run the rest of the handling with `request->callNext(request)`, and it must return an outcome.

This plugin refuses a gold drop of more than 10,000 gold and lets the host handle every other gold drop:

```cpp
#include <D2RLPlugin/api.h>
#include <cstring>

static const D2RL::NetworkService*               network;
static D2RL::Network::ClientCommandWrapperHandle wrapper = D2RL::Network::InvalidClientCommandWrapperHandle;

static auto __cdecl OnDropGold(const D2RL::PluginContext* context, const D2RL::Network::ClientCommandRequest* request, void*) noexcept -> D2RL::Network::ClientCommandOutcome {
	using D2RL::Network::ClientCommandOutcome;

	// A layout is valid only for a command of its exact size. Copy the bytes
	// instead of casting the pointer, because they are not aligned.
	if (request->size == D2RL::ClientCommands::DropGoldCommandSize) {
		D2RL::ClientCommands::DropGoldCommand command {};
		std::memcpy(&command, request->bytes, sizeof(command));

		if (command.amount > 10000) {
			context->LogWarn("A player tried to drop more than 10000 gold.");

			// callNext is not called, so the command stops here.
			return ClientCommandOutcome::Rejected;
		}
	}

	// Let the layers below handle the command, and keep their result.
	(void)request->callNext(request);
	return ClientCommandOutcome::PassThrough;
}

D2RL_PLUGIN_EXPORT auto D2RLoaderLoadPlugin(const D2RL::PluginContext* context) noexcept -> bool {
	if (context->QueryService(&network) != D2RL::ServiceQueryResult::Success) {
		return false;
	}

	// An older D2RLoader has a smaller table without the wrapper functions.
	if (!D2RL::HasNetworkServiceField(network, D2RL::NetworkServiceUnwrapClientCommandFieldEnd)) {
		return false;
	}

	const D2RL::Network::ClientCommandWrapperRegistration registration {
		.structSize = D2RL::Network::ClientCommandWrapperRegistrationSize,
		.opcode     = D2RL::ClientCommands::DropGoldOpcode,
		.callback   = OnDropGold,
		.userData   = nullptr,
	};
	return network->wrapClientCommand(context, &registration, &wrapper) == D2RL::Network::Result::Success;
}
```

A player with 500 gold who drops 120 gold reaches the host handler. A drop of 12,000 gold stops in this wrapper: the host result is 1, and the plugin log has a warning. The `client-command-wrapper` example is a complete plugin with two wrappers: one that logs and allows, and one that refuses.

**The chain.** Several plugins may wrap the same opcode. For one opcode, the wrappers and the host handler form a chain of layers. The plugin that loads first is the outer layer: it sees the command first. The handler of D2RLoader or of the game is the last layer. It is called the base.

```text
wrapper of plugin A  ->  wrapper of plugin B  ->  handler of D2RLoader or the game
(loaded first)           (loaded second)          (the base)
```

`callNext` in the callback of plugin A runs the wrapper of plugin B. `callNext` in the callback of plugin B runs the base. The load order is the order in which D2RLoader loads the plugins. A mod can set it with `load_order` in the `[d2rloader.plugins]` section of its settings. A plugin cannot choose another place. A wrapper that you register later, after the game started, still takes the place of its plugin. For example, plugin A loads before plugin B. If plugin B registers first, and plugin A registers later, the wrapper of plugin A is still the outer layer.

Write each wrapper so that it works at any place in the chain:

- **Call `callNext` unless you mean to stop the command.** A command that stops in your layer (you return without `callNext`) never reaches the layers below you. The plugins below you do not see it, and the base handler does not run. This is intended, so use it with care. Observers still get an event.
- **Do not depend on your place.** Another plugin may be above or below you.
- **Return quickly.** The host waits for your callback before it handles the next command. Do not wait for another thread, a lock that another thread may hold, a file, or the network.
- **Treat the data as read-only and short-lived.** The request and `bytes` are valid only during the call. Never write to `bytes`. You cannot change the command in this version. `callNext` takes no bytes.

**The request.** `ClientCommandRequest` has the `opcode`, the `clientId` of the sender, the `size` and `bytes` of the command, a `player` handle for the sender, and `callNext`. The `player` handle works like the handle from `getPeerPlayer`: use it only on the game thread, and do not keep it after the command. It can be `InvalidPlayerHandle` if D2RLoader cannot make a handle, so check it. Check `structSize` before you read a field that a later version may add.

**`callNext`.** It runs the layer below yours and returns the result of that layer. Use the result to look at what happened. Do not return it as a number.

- Call it at most once for each command. A second call does nothing and returns `Network::ClientCommandCallNextError` (the smallest `int64_t`). The layers below you do not run again.
- Call it only inside your callback and on the same thread. After the callback returns, `callNext` does nothing and returns `ClientCommandCallNextError`.
- The result can be any number. For example, a handler returns 4 when the host must retry the command. Compare the result with `ClientCommandCallNextError` only to find a call that failed.

**Outcomes.** The callback returns an outcome. D2RLoader turns it into the result of your layer. The layer above you sees that result as the return value of its `callNext`.

| Outcome | Result of your layer | Use it when |
|---|---|---|
| `Done` | 0 | Your plugin handled the command, or you want to hide the result of the layers below. |
| `Rejected` | 1 | You refuse the command. |
| `PassThrough` | The result of your `callNext` | You let the layers below handle the command and keep their result. |

`PassThrough` without a call to `callNext` has no result to return. D2RLoader treats it as `Done` and writes one log line for your wrapper. An outcome value that D2RLoader does not know is handled like `PassThrough`. A plugin cannot return a raw number. So a plugin cannot make a special result, such as the retry result 4, and `PassThrough` is the only way to keep one.

**Observers and flags.** Observers run after the whole chain. The `owner` of the event is `Plugin` when at least one wrapper ran, and `result` is the final result. The flag `Dropped` is set when a wrapper returned `Rejected` without `callNext`, or when a D2RLoader handler dropped the command. A command that the host ignores (for example, the player is dead) does not reach the wrappers. Its event has the flag `Ignored`.

**The log.** When a wrapper is added or removed, D2RLoader writes one Info line with the chain of that opcode. For example: `Client command 0x47: wrappers plugin-a -> plugin-b -> D2RLoader handler`. The base is `D2RLoader handler` or `native handler`. A command that a wrapper stops writes no line.

**Limits and results.**

- One plugin may have one wrapper for each opcode. A second call for the same opcode returns `Result::AlreadyRegistered`.
- One opcode may have 8 wrappers (`MaxClientCommandWrappersPerOpcode`). All plugins together may have 64 (`MaxClientCommandWrappers`). A call over a limit returns `Result::LimitReached`.
- You can wrap an opcode only if the host has a handler for it: `0x01` to `0x63` and `0x65`. The opcodes `0x00`, `0x64`, `0x66`, and `0x67` or more return `Result::InvalidArgument`.
- A wrapper that you register while your plugin loads becomes active when the load finishes. A plugin that fails to load never has an active wrapper.

**Faults.** If a callback raises a structured exception, D2RLoader writes one error line and reports the plugin error as for any other plugin callback. During a game, that creates a crash report. At other times, it marks the plugin as failed and removes its wrappers. D2RLoader goes on with the layers below the failed layer, so the other plugins are not affected. If the plugin stays active, D2RLoader removes the wrapper after the third fault.

**Threads and lifetime.** The game thread calls the callback. Any thread may call `wrapClientCommand` and `unwrapClientCommand`. D2RLoader removes the wrappers of a plugin when the plugin unloads. `unwrapClientCommand` removes one wrapper earlier. When it returns, the callback is not running and will not run again. It waits if another thread is inside the callback, so do not call it while you hold a lock that the callback also takes. A callback may remove its own wrapper. A command that is already running keeps its list of layers, except for a layer that was removed: D2RLoader does not call a removed layer again. A new wrapper starts with the next command.

**Commands that the host retries.** The host handler of some commands can ask the host to retry the command later (the result 4). Examples are the move commands, the skill commands that start on a unit, and the pick-up command. A list of exact opcodes would be easy to get wrong, so treat every command as one that the host may retry. The chain then runs again for each retry, so your wrapper can see the same command more than once. Return `PassThrough` to keep the retry result. If you return `Done` or `Rejected`, the host does not retry.

**Only the host.** Only the host sees client commands. In a game that you join as a client, the callback gets no call. A local game has its host in the same process, so the callback gets the commands of the local player.

**Check the table.** Use `HasNetworkServiceField` with `NetworkServiceUnwrapClientCommandFieldEnd` before you call the wrapper functions. Older D2RLoader versions do not have them.

