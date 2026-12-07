---
title: Types
description: The structs, enums, callback types, and handles of the Plugin SDK, by header.
published: true
date: '2026-12-07T01:00:28.188Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:27.257Z'
---

<h2>Headers</h2>

<ul class="d2rl-services">
<li><a href="/en/sdk/api/types/chat-commands">chat_commands.h</a> <span class="d2rl-count">1 enum, 1 callback type</span></li>
<li><a href="/en/sdk/api/types/client-commands">client_commands.h</a> <span class="d2rl-count">7 structs</span></li>
<li><a href="/en/sdk/api/types/combat">combat.h</a> <span class="d2rl-count">14 structs, 9 enums, 7 callback types, 1 handle</span></li>
<li><a href="/en/sdk/api/types/console">console.h</a> <span class="d2rl-count">2 structs, 4 enums, 1 callback type</span></li>
<li><a href="/en/sdk/api/types/context">context.h</a> <span class="d2rl-count">1 struct, 3 callback types</span></li>
<li><a href="/en/sdk/api/types/custom-tables">custom_tables.h</a> <span class="d2rl-count">3 structs, 4 enums, 1 handle</span></li>
<li><a href="/en/sdk/api/types/data-tables">data_tables.h</a> <span class="d2rl-count">2 structs, 3 enums</span></li>
<li><a href="/en/sdk/api/types/diagnostics">diagnostics.h</a> <span class="d2rl-count">3 structs, 4 enums, 1 handle</span></li>
<li><a href="/en/sdk/api/types/encounters">encounters.h</a> <span class="d2rl-count">11 structs, 2 enums, 3 callback types, 1 handle</span></li>
<li><a href="/en/sdk/api/types/game-rules">game_rules.h</a> <span class="d2rl-count">2 structs, 1 enum, 1 callback type, 1 handle</span></li>
<li><a href="/en/sdk/api/types/handles">handles.h</a> <span class="d2rl-count">2 handles</span></li>
<li><a href="/en/sdk/api/types/hooks">hooks.h</a> <span class="d2rl-count">1 struct</span></li>
<li><a href="/en/sdk/api/types/http">http.h</a> <span class="d2rl-count">3 structs, 2 enums, 1 callback type, 1 handle</span></li>
<li><a href="/en/sdk/api/types/input">input.h</a> <span class="d2rl-count">5 structs, 8 enums, 2 callback types, 2 handles</span></li>
<li><a href="/en/sdk/api/types/inventory">inventory.h</a> <span class="d2rl-count">10 structs, 9 enums, 2 callback types, 1 handle</span></li>
<li><a href="/en/sdk/api/types/item">item.h</a> <span class="d2rl-count">24 structs, 14 enums, 1 callback type</span></li>
<li><a href="/en/sdk/api/types/item-interactions">item_interactions.h</a> <span class="d2rl-count">2 structs, 5 enums, 1 callback type, 1 handle</span></li>
<li><a href="/en/sdk/api/types/lifecycle">lifecycle.h</a> <span class="d2rl-count">1 struct, 2 enums</span></li>
<li><a href="/en/sdk/api/types/lifecycle-events">lifecycle_events.h</a> <span class="d2rl-count">9 structs, 3 enums, 4 callback types, 1 handle</span></li>
<li><a href="/en/sdk/api/types/localization">localization.h</a> <span class="d2rl-count">1 enum</span></li>
<li><a href="/en/sdk/api/types/mutations">mutations.h</a> <span class="d2rl-count">5 structs, 3 enums, 2 handles</span></li>
<li><a href="/en/sdk/api/types/network">network.h</a> <span class="d2rl-count">13 structs, 11 enums, 11 callback types, 7 handles</span></li>
<li><a href="/en/sdk/api/types/overlay">overlay.h</a> <span class="d2rl-count">13 structs, 2 enums, 1 callback type, 2 handles</span></li>
<li><a href="/en/sdk/api/types/panels">panels.h</a> <span class="d2rl-count">5 structs, 8 enums, 3 handles</span></li>
<li><a href="/en/sdk/api/types/patching">patching.h</a> <span class="d2rl-count">1 enum</span></li>
<li><a href="/en/sdk/api/types/plugin-communication">plugin_communication.h</a> <span class="d2rl-count">7 structs, 1 enum, 1 callback type, 2 handles</span></li>
<li><a href="/en/sdk/api/types/resources">resources.h</a> <span class="d2rl-count">2 structs, 2 enums, 1 handle</span></li>
<li><a href="/en/sdk/api/types/server-commands">server_commands.h</a> <span class="d2rl-count">4 structs</span></li>
<li><a href="/en/sdk/api/types/services">services.h</a> <span class="d2rl-count">2 enums</span></li>
<li><a href="/en/sdk/api/types/shared-events">shared_events.h</a> <span class="d2rl-count">8 structs, 8 enums, 4 callback types, 1 handle</span></li>
<li><a href="/en/sdk/api/types/stats">stats.h</a> <span class="d2rl-count">2 structs, 2 enums, 1 callback type, 1 handle</span></li>
<li><a href="/en/sdk/api/types/threads">threads.h</a> <span class="d2rl-count">1 enum, 1 callback type</span></li>
<li><a href="/en/sdk/api/types/widgets">widgets.h</a> <span class="d2rl-count">4 structs, 2 enums, 1 handle</span></li>
</ul>

<h2>Native (D2R) types</h2>

<p>The layout or the numbers of these types are those of the game. All other types are types of D2RLoader.</p>

<table class="d2rl-functions"><thead><tr><th>Type</th><th>Header</th><th>What it is</th></tr></thead><tbody>
<tr><td><a href="/en/sdk/api/types/client-commands/advanced-stash-item-command">ClientCommands::AdvancedStashItemCommand</a> <span class="d2rl-new">NEW</span></td><td>client_commands.h</td><td>Requests a change to the player's advanced stash, which holds gems, runes, and materials. The command has 25 bytes.</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/client-share-command-header">ClientCommands::ClientShareCommandHeader</a></td><td>client_commands.h</td><td>Starts the command that shares one player's data. The host stores the whole command and relays the data to other players.</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/debug-data-request-command">ClientCommands::DebugDataRequestCommand</a></td><td>client_commands.h</td><td>Requests debug data about the host game. The host answers only when its debug tools are on.</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/drop-gold-command">ClientCommands::DropGoldCommand</a></td><td>client_commands.h</td><td>Requests that the host drop part or all of the player's carried gold on the ground.</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/set-chronicle-cosmetics-command">ClientCommands::SetChronicleCosmeticsCommand</a></td><td>client_commands.h</td><td>Requests that the host turn one Chronicle reward cosmetic on or off.</td></tr>
<tr><td><a href="/en/sdk/api/types/client-commands/stat-change-command">ClientCommands::StatChangeCommand</a></td><td>client_commands.h</td><td>Requests that the host spend the player's free stat points on one base stat.</td></tr>
<tr><td><a href="/en/sdk/api/types/input/key">Input::Key</a></td><td>input.h</td><td>Names the stable Windows virtual-key values that D2R uses. D2RLoader uses them for action bindings. D2R's private modifier encoding is not part of the plugin ABI.</td></tr>
<tr><td><a href="/en/sdk/api/types/item/quality">Items::Quality</a></td><td>item.h</td><td>Identifies the game's item quality in a snapshot or selects a quality for creation or preview.</td></tr>
<tr><td><a href="/en/sdk/api/types/item-interactions/modifier">ItemInteractions::Modifier</a></td><td>item_interactions.h</td><td>Gives the game bits for the modifier keys reported with an item activation.</td></tr>
<tr><td><a href="/en/sdk/api/types/lifecycle-events/unit-type">Lifecycle::UnitType</a></td><td>lifecycle_events.h</td><td>Identifies the kind of unit in a unit identity. The unit values match D2R's native unit types.</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/correct-path-command">ServerCommands::CorrectPathCommand</a></td><td>server_commands.h</td><td>Tells the client how to correct the local player's path. The command always has 206 bytes.</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/path-point">ServerCommands::PathPoint</a></td><td>server_commands.h</td><td>Holds one tile position that the host sends as part of a path correction.</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/play-sound-command">ServerCommands::PlaySoundCommand</a></td><td>server_commands.h</td><td>Tells the client to play a sound from a unit. The command has 8 bytes.</td></tr>
<tr><td><a href="/en/sdk/api/types/server-commands/warp-xycommand">ServerCommands::WarpXYCommand</a> <span class="d2rl-new">NEW</span></td><td>server_commands.h</td><td>Tells the client to move a unit to a tile without walking. The game calls this a warp. The command has 11 bytes.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api">API Reference</a></p>

