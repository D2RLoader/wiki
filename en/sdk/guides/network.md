---
title: Local and TCP/IP Messages
description: Send small private plugin messages in local and TCP/IP games.
published: true
date: '2026-12-07T00:57:58.270Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:58.270Z'
---

# Local and TCP/IP Messages

Use `NetworkService` for small private plugin messages in local and TCP/IP games. Register a non-zero local channel id while the plugin loads. D2RLoader combines it with the plugin id and scope, so another plugin may use the same number. The client and host connect only when their 64-bit `compatibilityToken` values match.

Call `connectToHost` after entering a supported game. Local games and the TCP/IP host connect inside the same process. A TCP/IP client makes a private handshake with the host. An optional callback reports connecting, connected, rejected, and disconnected states. It also reports when the game ends. If a connection times out or returns `HostUnavailable`, call `connectToHost` again to retry. `sendToHost` sends to the host callback. The host replies to its `PeerHandle` with `sendToClient`.

For a player change, keep the peer handle, queue a game callback, and call `getPeerPlayer`. The returned `PlayerHandle` belongs to that connected player, which may not be the host's local player. Clients cannot look up host peers. Message ids are plugin-defined `uint16_t` values. D2RLoader copies each payload before the call returns.

`Network::MaxPayloadSize` is the largest payload of one message: 4096 bytes. One message is one network packet, so a message is never split or joined. The limit is the same for `sendToHost` and `sendToClient`. If `size` is larger, the call returns `Result::PayloadTooLarge` and sends nothing. For example, D2RLoader sends a payload of 4096 bytes and refuses a payload of 4097 bytes. Older D2RLoader versions allowed at most 224 bytes. A plugin that must also run with such a version should check the result and send smaller messages.

The traffic limit counts bytes, so a few large messages can use it up. The call then returns `Result::RateLimited`. Send the message again later.

The service is not available on Battle.net. It limits traffic from each plugin/peer pair and drops invalid packets without ending the game. Do not store callback data pointers or treat channel and peer handles as game pointers. Check `NetworkServiceRequiredSize` before using the full V1 table. This value is the end of the first V1 table (64 bytes) and does not grow when a field is added. Check the `FieldEnd` value of a newer field before you use it, as the next section shows.

