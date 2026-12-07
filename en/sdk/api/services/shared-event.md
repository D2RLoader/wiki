---
title: SharedEventService
description: The 8 functions of SharedEventService, declared in D2RLPlugin/shared_events.h.
published: true
date: '2026-12-07T01:00:09.741Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:20.764Z'
---

<p>The structs, enums, and handles of this service are on <a href="/en/sdk/api/types/shared-events">Types of shared_events.h</a>.</p>

<div class="d2rl-tags"><span><span class="d2rl-mark d2rl-client" title="Client"></span>Client</span><span><span class="d2rl-mark d2rl-server" title="Server (host)"></span>Server (host)</span><span><span class="d2rl-mark d2rl-shared" title="Shared"></span>Shared</span></div>

<h2>Functions</h2>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/register-ground-item-label-listener">registerGroundItemLabelListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/ground-item-label-listener">const GroundItemLabelListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Registers a listener that edits the name or color on a ground item label.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/register-item-tooltip-edit-listener">registerItemTooltipEditListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-edit-listener">const ItemTooltipEditListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Registers a listener that edits existing item tooltip text.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/register-item-tooltip-listener">registerItemTooltipListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/item-tooltip-listener">const ItemTooltipListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a listener that adds text to a displayed item tooltip.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-client" title="Client"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/register-ui-message-listener">registerUiMessageListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events/ui-message-listener">const UiMessageListener*</a> listener, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle*</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Registers a listener for UI messages before normal panel handling.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/unregister-ground-item-label-listener">unregisterGroundItemLabelListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Removes a listener that edits ground item labels.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/unregister-item-tooltip-edit-listener">unregisterItemTooltipEditListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.5.0</span> <span class="d2rl-flag d2rl-new">NEW</span></div>
<p>Removes a listener that edits existing item tooltip text.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/unregister-item-tooltip-listener">unregisterItemTooltipListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a listener that adds text to item tooltips.</p>
</div>

<div class="d2rl-entry">
<div class="d2rl-call"><span class="d2rl-mark d2rl-shared" title="Shared"></span><a class="d2rl-type" href="/en/sdk/api/types/shared-events/result">Result</a> SharedEventService.<a href="/en/sdk/api/services/shared-event/unregister-ui-message-listener">unregisterUiMessageListener</a>( <a class="d2rl-type" href="/en/sdk/api/types/context/plugin-context">const PluginContext*</a> context, <a class="d2rl-type" href="/en/sdk/api/types/shared-events">ListenerHandle</a> handle ) <span class="d2rl-flag">v0.2.0</span></div>
<p>Removes a listener for UI messages.</p>
</div>

