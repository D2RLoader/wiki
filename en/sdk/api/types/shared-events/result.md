---
title: SharedEvents::Result
description: Reports the result of registering or unregistering a shared event listener.
published: true
date: '2026-12-06T23:09:17.962Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:17.962Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/shared_events.h</span></div>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Success</span></td><td>0</td><td>D2RLoader registered or removed the listener.</td></tr>
<tr><td><span class="d2rl-type">InvalidArgument</span></td><td>1</td><td>A required argument is missing or an input fails validation.</td></tr>
<tr><td><span class="d2rl-type">Unsupported</span></td><td>2</td><td>A registration uses unsupported flags, a nonzero reserved field, or unsupported tooltip placement.</td></tr>
<tr><td><span class="d2rl-type">Unavailable</span></td><td>3</td><td>D2RLoader could not allocate or save the registration.</td></tr>
<tr><td><span class="d2rl-type">NotFound</span></td><td>4</td><td>The handle does not identify a registration of the requested listener type.</td></tr>
<tr><td><span class="d2rl-type">Busy</span></td><td>5</td><td>D2RLoader does not return this value from the shared event service.</td></tr>
<tr><td><span class="d2rl-type">OwnerInactive</span></td><td>6</td><td>D2RLoader could not obtain access to the plugin for the operation.</td></tr>
<tr><td><span class="d2rl-type">OwnerMismatch</span></td><td>7</td><td>The registration belongs to a different plugin or an earlier load of the same plugin.</td></tr>
<tr><td><span class="d2rl-type">CallbackFault</span></td><td>8</td><td>D2RLoader caught a fault during registration, such as a fault while reading the input or writing the handle.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/shared-event/register-ground-item-label-listener">SharedEventService.registerGroundItemLabelListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-item-tooltip-edit-listener">SharedEventService.registerItemTooltipEditListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-item-tooltip-listener">SharedEventService.registerItemTooltipListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-ui-message-listener">SharedEventService.registerUiMessageListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-ground-item-label-listener">SharedEventService.unregisterGroundItemLabelListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-item-tooltip-edit-listener">SharedEventService.unregisterItemTooltipEditListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-item-tooltip-listener">SharedEventService.unregisterItemTooltipListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-ui-message-listener">SharedEventService.unregisterUiMessageListener</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/shared-events">All types of D2RLPlugin/shared_events.h</a></p>

