---
title: Reimplemented functions
description: >-
  The 12 functions that D2RCore.dll exports by ordinal, declared in
  D2RLPlugin/reimplementation_exports.h.
published: true
date: '2026-12-07T01:03:11.311Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-07T01:03:11.311Z'
---

<p>A plugin gets one of these functions from <code>D2RCore.dll</code> by its ordinal, or it links the import library of D2RCore.dll. The SDK header only defines the function. This example gets the first function of the list:</p>

<pre class="codeblock hljs"><code class="language-cpp"><span class="hljs-keyword">const</span> HMODULE core = GetModuleHandleA(<span class="hljs-string">&quot;D2RCore.dll&quot;</span>);
<span class="hljs-keyword">const</span> <span class="hljs-keyword">auto</span> fn = reinterpret_cast&lt;D2RL::Reimplementations::GetLevelIdFromUnitFn&gt;(GetProcAddress(core, MAKEINTRESOURCEA(D2RL::Reimplementations::GetLevelIdFromUnitInfo.ordinal)));
</code></pre>

<p>D2RLPlugin/reimplementation_exports.h has the ordinal of each function in the constant <code>&lt;Name&gt;Info</code> and its function type <code>&lt;Name&gt;Fn</code>. Most plugins do not need these functions: use the services when they give what the plugin needs.</p>

<p>D2RCore.dll also has private exports for its own use. They are not part of the Plugin SDK, and this list does not show them.</p>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">int32_t</span> <a href="/en/sdk/api/reimplementations/get-level-id-from-unit">GetLevelIdFromUnit</a>( <span class="d2rl-type">const void*</span> unit ) <span class="d2rl-flag">#2000</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Returns the ID of the level that a unit is in. It reads the level through the current room of the unit.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">int32_t</span> <a href="/en/sdk/api/reimplementations/get-level-id-from-room-context">GetLevelIdFromRoomContext</a>( <span class="d2rl-type">const void*</span> roomContext ) <span class="d2rl-flag">#2001</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Returns the ID of the level of an active room, for example the room context of a unit.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">int32_t</span> <a href="/en/sdk/api/reimplementations/get-item-handedness-for-unit">GetItemHandednessForUnit</a>( <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">void*</span> item, <span class="d2rl-type">uint8_t</span> policy ) <span class="d2rl-flag">#2002</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Tells if a unit uses an item with one hand, two hands, or one or two hands. The class of a player can change the result.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/reimplementations/can-equip-item-pair">CanEquipItemPair</a>( <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">void*</span> firstItem, <span class="d2rl-type">void*</span> secondItem, <span class="d2rl-type">int32_t</span> bodyLocation, <span class="d2rl-type">uint32_t</span> flags ) <span class="d2rl-flag">#2003</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Tells if a unit can hold two items in its two hands at the same time, with the item-pair rules of D2R 3.2.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">uint32_t</span> <a href="/en/sdk/api/reimplementations/generate-unit-cast-id">GenerateUnitCastId</a>( <span class="d2rl-type">void*</span> game ) <span class="d2rl-flag">#2004</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Returns a new cast-group ID of a game. The game uses this ID to track damage and the next-hit delay of one cast.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">void</span> <a href="/en/sdk/api/reimplementations/set-unit-cast-id">SetUnitCastId</a>( <span class="d2rl-type">void*</span> unit, <span class="d2rl-type">uint32_t</span> castId ) <span class="d2rl-flag">#2005</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Sets the cast-group ID of a unit, for example a missile. Get a new ID from GenerateUnitCastId.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">bool</span> <a href="/en/sdk/api/reimplementations/try-get-monumod-constant">TryGetMonumodConstant</a>( <span class="d2rl-type">uint8_t</span> gameVersion, <span class="d2rl-type">uint32_t</span> rowId, <span class="d2rl-type">int32_t*</span> outValue ) <span class="d2rl-flag">#2006</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Reads the constants value of one MonUMod row from the loaded data tables.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">void</span> <a href="/en/sdk/api/reimplementations/cast-amplify-damage">CastAmplifyDamage</a>( <span class="d2rl-type">void*</span> game, <span class="d2rl-type">void*</span> unit ) <span class="d2rl-flag">#2007</span> <span class="d2rl-flag">v0.2.0</span></div>
<p>Rolls the chance of a unit to cast Amplify Damage. On success, it curses the targets in a radius around the unit.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">uint8_t</span> <a href="/en/sdk/api/reimplementations/get-act-from-level-id">GetActFromLevelId</a>( <span class="d2rl-type">uint8_t</span> gameVersion, <span class="d2rl-type">int32_t</span> levelId ) <span class="d2rl-flag">#2008</span> <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Returns the zero-based act of a level from the Act column of its Levels row.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">uint32_t</span> <a href="/en/sdk/api/reimplementations/place-outdoor-preset-group">PlaceOutdoorPresetGroup</a>( <span class="d2rl-type">uint8_t</span> gameVersion, <span class="d2rl-type">void*</span> level, <span class="d2rl-type">int32_t</span> presetId, <span class="d2rl-type">int32_t</span> variant, <span class="d2rl-type">int32_t</span> offset, <span class="d2rl-type">int32_t</span> flags ) <span class="d2rl-flag">#2009</span> <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span> <span class="d2rl-flag d2rl-warn">TARGET-SPECIFIC</span></div>
<p>Places a preset in an outdoor level that the game generates now. It tries the inner cells of the level in a random order.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">uint16_t</span> <a href="/en/sdk/api/reimplementations/get-namespaced-string-id-or-default">GetNamespacedStringIdOrDefault</a>( <span class="d2rl-type">const StringView*</span> key, <span class="d2rl-type">uint16_t</span> missing ) <span class="d2rl-flag">#2010</span> <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Returns the string number of a key such as d2r:Key or mymod:Key. Give the number to GetNamespacedStringById.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-type">const char*</span> <a href="/en/sdk/api/reimplementations/get-namespaced-string-by-id">GetNamespacedStringById</a>( <span class="d2rl-type">uint16_t</span> id ) <span class="d2rl-flag">#2011</span> <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Returns the text of a string number in the current language, or the missing-string text of the game.</p>
</div>

