---
title: Outgoing Client Command Wrappers
description: Wrap the client commands before the client sends them.
published: true
date: '2026-12-07T00:57:58.758Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.758Z'
---

# Outgoing Client Command Wrappers

A wrapper for outgoing client commands is a callback that D2RLoader calls on the client before a client command leaves that client. (A client command is one message that a game client sends to the host. The section "Client Command Observers" explains it.) Use it when the client must refuse an action before the host gets the command. `wrapClientCommand` is different: it runs on the host, where the command arrives.

**Warning: the game does not know that a wrapper stopped a command.** The code of the game that runs before and after the send still runs, and the game may wait for an answer of the host that never comes. Stop a command only when you fully understand what the game does around it.

An Advanced Stash deposit (opcode 0x63, `AdvancedStashMove`) leaves nothing behind when you stop it. This is true for a deposit from the inventory (`param2` is 0) and for a deposit from a shared stash page (`param2` not 0). D2RLoader raises the mark of the stash category tab only when the host answers, so a stopped command leaves no mark, and the item stays in its place.

A wrapper is not a security check. A player without your plugin still sends the command. If the host must refuse it, also wrap the command on the host with `wrapClientCommand`.

Register a wrapper with `wrapOutgoingClientCommand`. Give it one opcode and a callback. The callback gets an `OutgoingClientCommandRequest`. It lets the command go on with `request->callNext(request)`, and it must return an outcome.

This plugin refuses each deposit into the Advanced Stash and lets the other Advanced Stash commands pass:

```cpp
#include <D2RLPlugin/api.h>
#include <cstring>

static const D2RL::NetworkService*                       network;
static D2RL::Network::OutgoingClientCommandWrapperHandle wrapper = D2RL::Network::InvalidOutgoingClientCommandWrapperHandle;

static auto __cdecl OnAdvancedStashCommand(const D2RL::PluginContext* context, const D2RL::Network::OutgoingClientCommandRequest* request, void*) noexcept
	-> D2RL::Network::OutgoingClientCommandOutcome {
	using D2RL::Network::OutgoingClientCommandOutcome;

	// A layout is valid only for a command of its exact size. Copy the bytes
	// instead of casting the pointer, because they are not aligned.
	if (request->size == D2RL::ClientCommands::AdvancedStashItemCommandSize) {
		D2RL::ClientCommands::AdvancedStashItemCommand command {};
		std::memcpy(&command, request->bytes, sizeof(command));

		if (command.subcommand == D2RL::ClientCommands::AdvancedStashMove) {
			context->LogInfo("Refused a deposit into the Advanced Stash.");

			// callNext is not called, so the command is not sent.
			return OutgoingClientCommandOutcome::Rejected;
		}
	}

	// Let the layers below send the command.
	(void)request->callNext(request);
	return OutgoingClientCommandOutcome::PassThrough;
}

D2RL_PLUGIN_EXPORT auto D2RLoaderLoadPlugin(const D2RL::PluginContext* context) noexcept -> bool {
	if (context->QueryService(&network) != D2RL::ServiceQueryResult::Success) {
		return false;
	}

	// An older D2RLoader has a smaller table without these functions.
	if (!D2RL::HasNetworkServiceField(network, D2RL::NetworkServiceUnwrapOutgoingClientCommandFieldEnd)) {
		return false;
	}

	const D2RL::Network::OutgoingClientCommandWrapperRegistration registration {
		.structSize = D2RL::Network::OutgoingClientCommandWrapperRegistrationSize,
		.opcode     = D2RL::ClientCommands::AdvancedStashItemOpcode,
		.callback   = OnAdvancedStashCommand,
		.userData   = nullptr,
	};
	return network->wrapOutgoingClientCommand(context, &registration, &wrapper) == D2RL::Network::Result::Success;
}
```

**The chain.** Several plugins may wrap the same opcode. For one opcode, the wrappers and the sender of D2RLoader form a chain of layers. The plugin that loads first is the outer layer: it sees the command first. The sender is the last layer. It is called the base, and it gives the command to the connection. A layer runs the layer below it with `callNext`, at most once for each command. A command that a layer does not pass on is not sent, and the layers below do not see it. When you add or remove a wrapper, D2RLoader writes the chain of that opcode to its log:

```text
Outgoing client command 0x63: wrappers plugin-a -> plugin-b -> sender
```

**The outcome.** Return `PassThrough` after you called `callNext`. Return `Rejected` when you stop a command, so that the layer above you can tell: its `callNext` returns
1. `Done` is for a layer that handled the command itself. For a layer that did not call `callNext`, all three outcomes stop the command.

**What a wrapper sees.**

- The client commands that the game sends: the opcodes with a handler on the host, which are the same opcodes as for `wrapClientCommand`. `wrapOutgoingClientCommand` returns `Result::InvalidArgument` for the other opcodes (for example 0x00, 0x64, 0x66, and 0x67 and above).
- The commands that D2RLoader sends in place of the game, for example the Advanced Stash deposit and the gold pickup.
- Only a command that is really sent. The game does not send a command again when its bytes are the same as the bytes of the last sent command. Such a repeat never reaches a wrapper. A command that a wrapper stopped does not count as sent, so the same command reaches the wrappers again when the game sends it again.
- A large command (more than 512 bytes, for example a transmute with many items) whole, before D2RLoader packs it for the connection.
- Not the private messages of D2RLoader (for example the plugin channels and the requests of D2RLoader's own panels), and not the system messages of the game.

A wrapper cannot change the bytes of a command.

**Limits.** One opcode can have at most 8 wrappers, and all plugins together at most
64. A call over a limit returns `Result::LimitReached`. One plugin may have one wrapper for each opcode. A second call returns `Result::AlreadyRegistered`. These limits are separate from the limits of the other wrapper kinds.

**Faults, threads, and lifetime.** These rules are the same as for the server command wrappers above. The thread that sends the command calls the callback. This is the game thread of the client. Return quickly, and do not wait for another thread, a lock, a file, or the network. `request->player` is a handle for the local player, or `InvalidPlayerHandle`.

**Only a client.** Only a client sends client commands. A game that you host without a local player (a dedicated host) gives the wrapper no call. A local game has its client in the same process, so the callback gets the commands that the local player sends.

**Check the table.** Use `HasNetworkServiceField` with `NetworkServiceUnwrapOutgoingClientCommandFieldEnd` before you call the two functions. D2RLoader 1.4.0 and older do not have them.

