---
title: In-game Chat Commands
description: >-
  Add commands to the chat input of the game, reply to the typing player, and
  show local chat lines.
published: true
date: '2026-12-07T00:57:57.027Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.027Z'
---

# In-game Chat Commands

On D2RLoader 1.4.0, a client plugin can query `ChatCommandService` to add a command to the game's chat input. Register `"mymod"` without the slash. `/mymod status` and `/MYMOD status` both call the plugin with `"status"`. The callback can call `reply` to display text only in the typing player's chat. Use `MaxNameBytes` and `MaxReplyBytes` from `D2RL::ChatCommands` for the limits.

From D2RLoader 1.4.1, `MaxReplyBytes` is 256, because the game shows at most 256 bytes of such a line. It was 512 before. A longer text returns `InvalidArgument`, and no line is shown.

The native chat list suggests plugin commands as you type. Press Tab to accept the selected suggestion, or the only suggestion if it is a plugin command. Native commands keep priority. Plugin commands do not appear in `/help`. The service is unavailable in headless processes.

D2RLoader removes registrations when the plugin unloads or fails to load. Use `unregisterCommand` to stop a command earlier. The loader allows an invocation already in progress to finish. Keep its user data alive until it returns.

From D2RLoader 1.4.1, `postLocalLine` shows one line in the local player's chat without a chat command. Use it for a message from a timer, a network message, or a UI task. Only the local player sees the line, and D2RLoader sends no packet.

- Call it on the UI thread. On another thread it returns `Busy`. Queue a UI task with `ThreadService` and call it there.
- The local player must be in a game. Else it returns `Unavailable`.
- D2RLoader does not keep a line for later. When the result is not `Success`, the line is not shown.
- The text has the same limit as a reply: `MaxReplyBytes` bytes of UTF-8.

D2RLoader 1.4.0 does not have this function, so check the table first:

```cpp
if (D2RL::HasChatCommandServiceField(chat, D2RL::ChatCommandServicePostLocalLineFieldEnd)) {
	chat->postLocalLine(ctx, "The trade is complete.");
}
```

See the [chat command sample](https://github.com/D2RLoader/PluginSDK/blob/master/examples/chat-command/chat_command_sample_plugin.cpp).

