---
title: ItemService.editNativeItem
description: >-
  Gives a synchronous callback a native pointer to an existing item on the game
  thread.
published: true
date: '2026-12-06T23:08:09.153Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:09.153Z'
---

<div class="d2rl-signature"><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> editNativeItem( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item, <a class="d2rl-type" href="/en/sdk/api/types/item/native-item-edit-callback">NativeItemEditCallback</a> callback, <span class="d2rl-type">void*</span> userData )</div>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span>Game thread</span><span>After load</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/item.h</span></div>

<p>The plugin must declare PluginFlags::NativeHooks. The pointer expires when the callback returns. D2RLoader does not validate or publish the changes that the callback makes.</p>

<h2>Arguments</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context<br>The plugin context.</div></div>
<div><span class="d2rl-n">2</span><div><a class="d2rl-type" href="/en/sdk/api/types/handles">ItemHandle</a> item<br>The handle of the item to access.</div></div>
<div><span class="d2rl-n">3</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/native-item-edit-callback">NativeItemEditCallback</a> callback<br>The function that receives the native pointer. It must not be null.</div></div>
<div><span class="d2rl-n">4</span><div><span class="d2rl-type">void*</span> userData<br>The pointer to pass to callback. It can be null.</div></div>
</div>

<h2>Returns</h2>

<div class="d2rl-args">
<div><span class="d2rl-n">1</span><div><a class="d2rl-type" href="/en/sdk/api/types/item/result">Result</a> <br>One of these values:</div></div>
</div>

<table class="d2rl-results"><thead><tr><th>Value</th><th>When</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>The callback returned.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>The plugin did not declare Native Hooks, or D2RLoader could not find its plugin record.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>context or callback is null, or item is InvalidItemHandle.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>The call did not come from a game callback.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>D2RLoader could not get an active lease for the plugin.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>Another plugin owns the handle.</td></tr>
<tr><td><span class="d2rl-type">StaleHandle</span></td><td>The handle no longer identifies the same live server item in this session.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>D2RLoader could not read the item handle.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>D2RLoader caught a fault in the callback or elsewhere during the call.</td></tr>
</tbody></table>

<p class="d2rl-up"><a href="/en/sdk/api/services/item">All functions of ItemService</a></p>

