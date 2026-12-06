---
title: Items::NativeItemEditCallback
description: >-
  Gives the plugin temporary access to the game's server item unit during
  editNativeItem.
published: true
date: '2026-12-06T23:08:53.968Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:53.968Z'
---

<div class="d2rl-signature"><span class="d2rl-type">void</span> Items::NativeItemEditCallback( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <span class="d2rl-type">void*</span> nativeItem, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span>Callback type</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Called on the calling thread</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>The call runs synchronously on the game thread and requires PluginFlags::NativeHooks. D2RLoader does not validate or publish changes that the callback makes to the unit.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The non-null plugin context passed to editNativeItem.</div></div>
<div><span class="d2rl-n">2</span><div><span class="d2rl-type">void*</span> nativeItem<br>The non-null pointer to the native item unit. It is valid only during this call.</div></div>
<div><span class="d2rl-n">3</span><div><span class="d2rl-type">void*</span> userData<br>The pointer passed to editNativeItem. It may be null.</div></div>
</div>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/item/edit-native-item">ItemService.editNativeItem</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/item">All types of D2RLPlugin/item.h</a></p>

