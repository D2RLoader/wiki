---
title: PluginContext
description: >-
  Holds the data and API table for one plugin. D2RLoader fills it and passes it
  to the plugin during load.
published: true
date: '2026-12-06T23:08:35.125Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:35.125Z'
---

<div class="d2rl-tags"><span>Struct</span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/context.h</span></div>

<p>D2RLoader has already accepted abiVersion. Use contextSize to check which fields are present. Keep the original context pointer for SDK calls. The context and its per-plugin strings belong to D2RLoader.</p>

<h2>Fields</h2>

<table class="d2rl-fields"><thead><tr><th>Field</th><th>Type</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-name">contextSize</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The number of bytes available in this structure.</td></tr>
<tr><td><span class="d2rl-name">abiVersion</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The SDK ABI version that the plugin reported in PluginInfo and D2RLoader accepted.</td></tr>
<tr><td><span class="d2rl-name">api</span></td><td><span class="d2rl-type">const PluginApi*</span></td><td>The loader's function table for SDK calls.</td></tr>
<tr><td><span class="d2rl-name">loadScope</span></td><td><a class="d2rl-type" href="/en/sdk/api/types/lifecycle/load-scope">LoadScope</a></td><td>The global or mod scope from which D2RLoader loaded the plugin.</td></tr>
<tr><td><span class="d2rl-name">reserved0</span></td><td><span class="d2rl-type">uint32_t</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">exeBase</span></td><td><span class="d2rl-type">uintptr_t</span></td><td>The base address of the loaded D2R.exe image.</td></tr>
<tr><td><span class="d2rl-name">pluginId</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated ID from PluginInfo.</td></tr>
<tr><td><span class="d2rl-name">activeMod</span></td><td><span class="d2rl-type">const char*</span></td><td>The null-terminated name of the active mod, or null when none is active.</td></tr>
<tr><td><span class="d2rl-name">modDirectory</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The active mod's directory as a null-terminated wide string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">pluginConfigPath</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The plugin's TOML config path as a null-terminated wide string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">pluginLogPath</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The plugin's log path as a null-terminated wide string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">reserved</span></td><td><span class="d2rl-type">uintptr_t[4]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
<tr><td><span class="d2rl-name">scopeRootDirectory</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The root directory for this load scope as a null-terminated wide string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">pluginDirectory</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The directory containing the plugin DLL as a null-terminated wide string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">pluginPath</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The plugin DLL path as a null-terminated wide string.</td></tr>
<tr><td><span class="d2rl-name">modSupportDirectory</span></td><td><span class="d2rl-type">const wchar_t*</span></td><td>The active mod's D2RLoader support directory as a null-terminated wide string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">buildVersion</span></td><td><span class="d2rl-type">const char*</span></td><td>The game build version as a null-terminated string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">buildName</span></td><td><span class="d2rl-type">const char*</span></td><td>The game build name as a null-terminated string, or null when unavailable.</td></tr>
<tr><td><span class="d2rl-name">runtimeFlags</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The flags that the launcher recorded for this game process.</td></tr>
<tr><td><span class="d2rl-name">launchPlatform</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The launch platform value that the launcher recorded for this game process.</td></tr>
<tr><td><span class="d2rl-name">modDataVersionBuild</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The mod data version's build number that the launcher recorded for this game process.</td></tr>
<tr><td><span class="d2rl-name">loaderVersionNumber</span></td><td><span class="d2rl-type">uint32_t</span></td><td>The version of the running D2RLoader as one number that a plugin can compare: major * 65536 + minor * 256 + patch. MakeLoaderVersionNumber builds the same number. The value is 0 in a D2RLoader before 1.4.1. Those versions do not report their version. Example: D2RLoader 1.4.1 gives 0x010401. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-name">loaderVersion</span></td><td><span class="d2rl-type">const char*</span></td><td>The version text of the running D2RLoader, for example &quot;1.4.1&quot; or &quot;1.4.1-preview.4&quot;. Use it for a log line or a message. Compare versions with loaderVersionNumber. The pointer is null in a D2RLoader before 1.4.1. The text stays valid until the process ends. <span class="d2rl-since">Since SDK 0.5.0</span> <span class="d2rl-new">NEW</span></td></tr>
<tr><td><span class="d2rl-name">reserved2</span></td><td><span class="d2rl-type">uintptr_t[3]</span></td><td>Reserved for a later SDK release. Keep it zero.</td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/check-expected-bytes">PluginApi.checkExpectedBytes</a></li>
<li><a href="/en/sdk/api/plugin-api/ensure-config">PluginApi.ensureConfig</a></li>
<li><a href="/en/sdk/api/plugin-api/install-inline-hook">PluginApi.installInlineHook</a></li>
<li><a href="/en/sdk/api/plugin-api/log-error">PluginApi.logError</a></li>
<li><a href="/en/sdk/api/plugin-api/log-info">PluginApi.logInfo</a></li>
<li><a href="/en/sdk/api/plugin-api/log-warn">PluginApi.logWarn</a></li>
<li><a href="/en/sdk/api/plugin-api/patch-bytes">PluginApi.patchBytes</a></li>
<li><a href="/en/sdk/api/plugin-api/patch-fill">PluginApi.patchFill</a></li>
<li><a href="/en/sdk/api/plugin-api/patch-rel32">PluginApi.patchRel32</a></li>
<li><a href="/en/sdk/api/plugin-api/patch-write">PluginApi.patchWrite</a></li>
<li><a href="/en/sdk/api/plugin-api/query-service">PluginApi.queryService</a></li>
<li><a href="/en/sdk/api/plugin-api/read-config">PluginApi.readConfig</a></li>
<li><a href="/en/sdk/api/plugin-api/register-console-command">PluginApi.registerConsoleCommand</a></li>
<li><a href="/en/sdk/api/plugin-api/write-config">PluginApi.writeConfig</a></li>
<li><a href="/en/sdk/api/plugin-api/write-console-message">PluginApi.writeConsoleMessage</a></li>
<li><a href="/en/sdk/api/services/chat-command/post-local-line">ChatCommandService.postLocalLine</a></li>
<li><a href="/en/sdk/api/services/chat-command/register-command">ChatCommandService.registerCommand</a></li>
<li><a href="/en/sdk/api/services/chat-command/reply">ChatCommandService.reply</a></li>
<li><a href="/en/sdk/api/services/chat-command/unregister-command">ChatCommandService.unregisterCommand</a></li>
<li><a href="/en/sdk/api/services/combat/register-crushing-blow-listener">CombatService.registerCrushingBlowListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-damage-listener">CombatService.registerDamageListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-item-effect-listener">CombatService.registerItemEffectListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-proc-cast-listener">CombatService.registerProcCastListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-reflected-damage-listener">CombatService.registerReflectedDamageListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-skill-cost-listener">CombatService.registerSkillCostListener</a></li>
<li><a href="/en/sdk/api/services/combat/register-timed-state-listener">CombatService.registerTimedStateListener</a></li>
<li><a href="/en/sdk/api/services/combat/unregister-listener">CombatService.unregisterListener</a></li>
<li><a href="/en/sdk/api/services/custom-table/copy-rows">CustomTableService.copyRows</a></li>
<li><a href="/en/sdk/api/services/custom-table/get-table-info">CustomTableService.getTableInfo</a></li>
<li><a href="/en/sdk/api/services/custom-table/register-table">CustomTableService.registerTable</a></li>
<li><a href="/en/sdk/api/services/custom-table/unregister-table">CustomTableService.unregisterTable</a></li>
<li><a href="/en/sdk/api/services/data-table/find-row-by-code">DataTableService.findRowByCode</a></li>
<li><a href="/en/sdk/api/services/data-table/find-row-by-id">DataTableService.findRowById</a></li>
<li><a href="/en/sdk/api/services/data-table/get-row">DataTableService.getRow</a></li>
<li><a href="/en/sdk/api/services/data-table/get-table">DataTableService.getTable</a></li>
<li><a href="/en/sdk/api/services/diagnostics/enumerate-modification-ranges">DiagnosticsService.enumerateModificationRanges</a></li>
<li><a href="/en/sdk/api/services/diagnostics/enumerate-tracked-modifications">DiagnosticsService.enumerateTrackedModifications</a></li>
<li><a href="/en/sdk/api/services/diagnostics/query-hook-status">DiagnosticsService.queryHookStatus</a></li>
<li><a href="/en/sdk/api/services/encounter/register-provider">EncounterService.registerProvider</a></li>
<li><a href="/en/sdk/api/services/encounter/run-test-spawn">EncounterService.runTestSpawn</a></li>
<li><a href="/en/sdk/api/services/encounter/unregister-provider">EncounterService.unregisterProvider</a></li>
<li><a href="/en/sdk/api/services/game-rule/can-allocate-skill">GameRuleService.canAllocateSkill</a></li>
<li><a href="/en/sdk/api/services/game-rule/get-max-sockets">GameRuleService.getMaxSockets</a></li>
<li><a href="/en/sdk/api/services/game-rule/get-runtime-max-skill-level">GameRuleService.getRuntimeMaxSkillLevel</a></li>
<li><a href="/en/sdk/api/services/game-rule/get-total-max-stack">GameRuleService.getTotalMaxStack</a></li>
<li><a href="/en/sdk/api/services/game-rule/register-town-level">GameRuleService.registerTownLevel</a></li>
<li><a href="/en/sdk/api/services/game-rule/register-town-rule">GameRuleService.registerTownRule</a></li>
<li><a href="/en/sdk/api/services/game-rule/unregister-town-rule">GameRuleService.unregisterTownRule</a></li>
<li><a href="/en/sdk/api/services/http/cancel">HttpService.cancel</a></li>
<li><a href="/en/sdk/api/services/http/send">HttpService.send</a></li>
<li><a href="/en/sdk/api/services/input/get-binding">InputService.getBinding</a></li>
<li><a href="/en/sdk/api/services/input/register-action">InputService.registerAction</a></li>
<li><a href="/en/sdk/api/services/input/register-key-listener">InputService.registerKeyListener</a></li>
<li><a href="/en/sdk/api/services/input/unregister-action">InputService.unregisterAction</a></li>
<li><a href="/en/sdk/api/services/input/unregister-key-listener">InputService.unregisterKeyListener</a></li>
<li><a href="/en/sdk/api/services/inventory/configure-player-page">InventoryService.configurePlayerPage</a></li>
<li><a href="/en/sdk/api/services/inventory/configure-player-page-charm-policy">InventoryService.configurePlayerPageCharmPolicy</a></li>
<li><a href="/en/sdk/api/services/inventory/configure-player-page-item-policy">InventoryService.configurePlayerPageItemPolicy</a></li>
<li><a href="/en/sdk/api/services/inventory/execute-local-player-move">InventoryService.executeLocalPlayerMove</a></li>
<li><a href="/en/sdk/api/services/inventory/for-each-ground-item">InventoryService.forEachGroundItem</a></li>
<li><a href="/en/sdk/api/services/inventory/for-each-inventory-item">InventoryService.forEachInventoryItem</a></li>
<li><a href="/en/sdk/api/services/inventory/get-cursor-item">InventoryService.getCursorItem</a></li>
<li><a href="/en/sdk/api/services/inventory/get-equipped-item">InventoryService.getEquippedItem</a></li>
<li><a href="/en/sdk/api/services/inventory/get-local-player">InventoryService.getLocalPlayer</a></li>
<li><a href="/en/sdk/api/services/inventory/get-player-page-configuration-info">InventoryService.getPlayerPageConfigurationInfo</a></li>
<li><a href="/en/sdk/api/services/inventory/get-registration-info">InventoryService.getRegistrationInfo</a></li>
<li><a href="/en/sdk/api/services/inventory/is-item-type-code-known">InventoryService.isItemTypeCodeKnown</a></li>
<li><a href="/en/sdk/api/services/inventory/register-player-page">InventoryService.registerPlayerPage</a></li>
<li><a href="/en/sdk/api/services/inventory/unregister-player-page">InventoryService.unregisterPlayerPage</a></li>
<li><a href="/en/sdk/api/services/item-interaction/register-listener">ItemInteractionService.registerListener</a></li>
<li><a href="/en/sdk/api/services/item-interaction/unregister-listener">ItemInteractionService.unregisterListener</a></li>
<li><a href="/en/sdk/api/services/item/augment-item-affix">ItemService.augmentItemAffix</a></li>
<li><a href="/en/sdk/api/services/item/create-item">ItemService.createItem</a></li>
<li><a href="/en/sdk/api/services/item/destroy-item">ItemService.destroyItem</a></li>
<li><a href="/en/sdk/api/services/item/edit-item">ItemService.editItem</a></li>
<li><a href="/en/sdk/api/services/item/edit-native-item">ItemService.editNativeItem</a></li>
<li><a href="/en/sdk/api/services/item/execute-existing-item-transaction">ItemService.executeExistingItemTransaction</a></li>
<li><a href="/en/sdk/api/services/item/execute-transaction">ItemService.executeTransaction</a></li>
<li><a href="/en/sdk/api/services/item/get-item-details">ItemService.getItemDetails</a></li>
<li><a href="/en/sdk/api/services/item/get-item-info">ItemService.getItemInfo</a></li>
<li><a href="/en/sdk/api/services/item/get-item-preview-tooltip">ItemService.getItemPreviewTooltip</a></li>
<li><a href="/en/sdk/api/services/item/get-item-tooltip">ItemService.getItemTooltip</a></li>
<li><a href="/en/sdk/api/services/item/pick-up-ground-item">ItemService.pickUpGroundItem</a></li>
<li><a href="/en/sdk/api/services/item/split-stack">ItemService.splitStack</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-character-created-listener">LifecycleService.registerCharacterCreatedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-data-tables-loaded-listener">LifecycleService.registerDataTablesLoadedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-gameplay-event-listener">LifecycleService.registerGameplayEventListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/register-monster-death-listener">LifecycleService.registerMonsterDeathListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-character-created-listener">LifecycleService.unregisterCharacterCreatedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-data-tables-loaded-listener">LifecycleService.unregisterDataTablesLoadedListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-gameplay-event-listener">LifecycleService.unregisterGameplayEventListener</a></li>
<li><a href="/en/sdk/api/services/lifecycle/unregister-monster-death-listener">LifecycleService.unregisterMonsterDeathListener</a></li>
<li><a href="/en/sdk/api/services/localization/get-string-by-id">LocalizationService.getStringById</a></li>
<li><a href="/en/sdk/api/services/localization/get-string-by-key">LocalizationService.getStringByKey</a></li>
<li><a href="/en/sdk/api/services/mutation/begin-transaction">MutationService.beginTransaction</a></li>
<li><a href="/en/sdk/api/services/mutation/cancel-transaction">MutationService.cancelTransaction</a></li>
<li><a href="/en/sdk/api/services/mutation/commit">MutationService.commit</a></li>
<li><a href="/en/sdk/api/services/mutation/get-inline-hook-original">MutationService.getInlineHookOriginal</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-byte-patch">MutationService.stageBytePatch</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-inline-hook">MutationService.stageInlineHook</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-rel32-patch">MutationService.stageRel32Patch</a></li>
<li><a href="/en/sdk/api/services/mutation/stage-relay">MutationService.stageRelay</a></li>
<li><a href="/en/sdk/api/services/network/connect-to-host">NetworkService.connectToHost</a></li>
<li><a href="/en/sdk/api/services/network/get-channel-info">NetworkService.getChannelInfo</a></li>
<li><a href="/en/sdk/api/services/network/get-peer-player">NetworkService.getPeerPlayer</a></li>
<li><a href="/en/sdk/api/services/network/observe-client-commands">NetworkService.observeClientCommands</a></li>
<li><a href="/en/sdk/api/services/network/observe-server-commands">NetworkService.observeServerCommands</a></li>
<li><a href="/en/sdk/api/services/network/register-channel">NetworkService.registerChannel</a></li>
<li><a href="/en/sdk/api/services/network/send-to-client">NetworkService.sendToClient</a></li>
<li><a href="/en/sdk/api/services/network/send-to-host">NetworkService.sendToHost</a></li>
<li><a href="/en/sdk/api/services/network/unobserve-client-commands">NetworkService.unobserveClientCommands</a></li>
<li><a href="/en/sdk/api/services/network/unobserve-server-commands">NetworkService.unobserveServerCommands</a></li>
<li><a href="/en/sdk/api/services/network/unregister-channel">NetworkService.unregisterChannel</a></li>
<li><a href="/en/sdk/api/services/network/unwrap-client-command">NetworkService.unwrapClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/unwrap-outgoing-client-command">NetworkService.unwrapOutgoingClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/unwrap-server-command">NetworkService.unwrapServerCommand</a></li>
<li><a href="/en/sdk/api/services/network/wrap-client-command">NetworkService.wrapClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/wrap-outgoing-client-command">NetworkService.wrapOutgoingClientCommand</a></li>
<li><a href="/en/sdk/api/services/network/wrap-server-command">NetworkService.wrapServerCommand</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-filled-rectangle">OverlayService.drawFilledRectangle</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-line">OverlayService.drawLine</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-rectangle">OverlayService.drawRectangle</a></li>
<li><a href="/en/sdk/api/services/overlay/draw-text">OverlayService.drawText</a></li>
<li><a href="/en/sdk/api/services/overlay/get-metrics">OverlayService.getMetrics</a></li>
<li><a href="/en/sdk/api/services/overlay/measure-text">OverlayService.measureText</a></li>
<li><a href="/en/sdk/api/services/overlay/pop-clip">OverlayService.popClip</a></li>
<li><a href="/en/sdk/api/services/overlay/push-clip">OverlayService.pushClip</a></li>
<li><a href="/en/sdk/api/services/overlay/register-frame-callback">OverlayService.registerFrameCallback</a></li>
<li><a href="/en/sdk/api/services/overlay/unregister-frame-callback">OverlayService.unregisterFrameCallback</a></li>
<li><a href="/en/sdk/api/services/panel/bind-player-page-grid">PanelService.bindPlayerPageGrid</a></li>
<li><a href="/en/sdk/api/services/panel/close-panel">PanelService.closePanel</a></li>
<li><a href="/en/sdk/api/services/panel/get-panel-info">PanelService.getPanelInfo</a></li>
<li><a href="/en/sdk/api/services/panel/open-panel">PanelService.openPanel</a></li>
<li><a href="/en/sdk/api/services/panel/register-child-layout">PanelService.registerChildLayout</a></li>
<li><a href="/en/sdk/api/services/panel/register-controller-route">PanelService.registerControllerRoute</a></li>
<li><a href="/en/sdk/api/services/panel/register-panel">PanelService.registerPanel</a></li>
<li><a href="/en/sdk/api/services/panel/toggle-panel">PanelService.togglePanel</a></li>
<li><a href="/en/sdk/api/services/panel/unregister-child-layout">PanelService.unregisterChildLayout</a></li>
<li><a href="/en/sdk/api/services/panel/unregister-controller-route">PanelService.unregisterControllerRoute</a></li>
<li><a href="/en/sdk/api/services/panel/unregister-panel">PanelService.unregisterPanel</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/acquire-service">PluginCommunicationService.acquireService</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/publish-event">PluginCommunicationService.publishEvent</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/publish-service">PluginCommunicationService.publishService</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/release-service">PluginCommunicationService.releaseService</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/subscribe-event">PluginCommunicationService.subscribeEvent</a></li>
<li><a href="/en/sdk/api/services/plugin-communication/unsubscribe-event">PluginCommunicationService.unsubscribeEvent</a></li>
<li><a href="/en/sdk/api/services/resource/get-registration-info">ResourceService.getRegistrationInfo</a></li>
<li><a href="/en/sdk/api/services/resource/register-resource">ResourceService.registerResource</a></li>
<li><a href="/en/sdk/api/services/resource/unregister-resource">ResourceService.unregisterResource</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-ground-item-label-listener">SharedEventService.registerGroundItemLabelListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-item-tooltip-edit-listener">SharedEventService.registerItemTooltipEditListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-item-tooltip-listener">SharedEventService.registerItemTooltipListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/register-ui-message-listener">SharedEventService.registerUiMessageListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-ground-item-label-listener">SharedEventService.unregisterGroundItemLabelListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-item-tooltip-edit-listener">SharedEventService.unregisterItemTooltipEditListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-item-tooltip-listener">SharedEventService.unregisterItemTooltipListener</a></li>
<li><a href="/en/sdk/api/services/shared-event/unregister-ui-message-listener">SharedEventService.unregisterUiMessageListener</a></li>
<li><a href="/en/sdk/api/services/stat/read-unit-stat">StatService.readUnitStat</a></li>
<li><a href="/en/sdk/api/services/stat/refresh-unit-stat">StatService.refreshUnitStat</a></li>
<li><a href="/en/sdk/api/services/stat/register-stat-rule">StatService.registerStatRule</a></li>
<li><a href="/en/sdk/api/services/stat/set-unit-stat">StatService.setUnitStat</a></li>
<li><a href="/en/sdk/api/services/stat/unregister-stat-rule">StatService.unregisterStatRule</a></li>
<li><a href="/en/sdk/api/services/thread/run-on-game-thread">ThreadService.runOnGameThread</a></li>
<li><a href="/en/sdk/api/services/thread/run-on-ui-thread">ThreadService.runOnUiThread</a></li>
<li><a href="/en/sdk/api/services/widget/clear-input-text">WidgetService.clearInputText</a></li>
<li><a href="/en/sdk/api/services/widget/dispatch-ui-action">WidgetService.dispatchUiAction</a></li>
<li><a href="/en/sdk/api/services/widget/find-panel">WidgetService.findPanel</a></li>
<li><a href="/en/sdk/api/services/widget/find-widget">WidgetService.findWidget</a></li>
<li><a href="/en/sdk/api/services/widget/focus-widget">WidgetService.focusWidget</a></li>
<li><a href="/en/sdk/api/services/widget/get-dropdown-selection">WidgetService.getDropdownSelection</a></li>
<li><a href="/en/sdk/api/services/widget/get-input-text">WidgetService.getInputText</a></li>
<li><a href="/en/sdk/api/services/widget/get-slider-value">WidgetService.getSliderValue</a></li>
<li><a href="/en/sdk/api/services/widget/get-text">WidgetService.getText</a></li>
<li><a href="/en/sdk/api/services/widget/get-toggle-state">WidgetService.getToggleState</a></li>
<li><a href="/en/sdk/api/services/widget/get-widget-rect">WidgetService.getWidgetRect</a></li>
<li><a href="/en/sdk/api/services/widget/get-widget-screen-rect">WidgetService.getWidgetScreenRect</a></li>
<li><a href="/en/sdk/api/services/widget/get-widget-state">WidgetService.getWidgetState</a></li>
<li><a href="/en/sdk/api/services/widget/release-handle">WidgetService.releaseHandle</a></li>
<li><a href="/en/sdk/api/services/widget/set-dropdown-selection">WidgetService.setDropdownSelection</a></li>
<li><a href="/en/sdk/api/services/widget/set-dropdown-update-message">WidgetService.setDropdownUpdateMessage</a></li>
<li><a href="/en/sdk/api/services/widget/set-image-sprite">WidgetService.setImageSprite</a></li>
<li><a href="/en/sdk/api/services/widget/set-input-text">WidgetService.setInputText</a></li>
<li><a href="/en/sdk/api/services/widget/set-slider-value">WidgetService.setSliderValue</a></li>
<li><a href="/en/sdk/api/services/widget/set-text">WidgetService.setText</a></li>
<li><a href="/en/sdk/api/services/widget/set-toggle-state">WidgetService.setToggleState</a></li>
<li><a href="/en/sdk/api/services/widget/set-tooltip-text">WidgetService.setTooltipText</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-enabled">WidgetService.setWidgetEnabled</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-event-message">WidgetService.setWidgetEventMessage</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-rect">WidgetService.setWidgetRect</a></li>
<li><a href="/en/sdk/api/services/widget/set-widget-visible">WidgetService.setWidgetVisible</a></li>
<li><a href="/en/sdk/api/types/chat-commands/callback">ChatCommands::Callback</a></li>
<li><a href="/en/sdk/api/types/combat/crushing-blow-callback">Combat::CrushingBlowCallback</a></li>
<li><a href="/en/sdk/api/types/combat/damage-callback">Combat::DamageCallback</a></li>
<li><a href="/en/sdk/api/types/combat/item-effect-callback">Combat::ItemEffectCallback</a></li>
<li><a href="/en/sdk/api/types/combat/proc-cast-callback">Combat::ProcCastCallback</a></li>
<li><a href="/en/sdk/api/types/combat/reflected-damage-callback">Combat::ReflectedDamageCallback</a></li>
<li><a href="/en/sdk/api/types/combat/skill-cost-callback">Combat::SkillCostCallback</a></li>
<li><a href="/en/sdk/api/types/combat/timed-state-callback">Combat::TimedStateCallback</a></li>
<li><a href="/en/sdk/api/types/console/console-command-context">ConsoleCommandContext</a></li>
<li><a href="/en/sdk/api/types/context/load-plugin-fn">LoadPluginFn</a></li>
<li><a href="/en/sdk/api/types/encounters/decide-aura-fn">Encounters::DecideAuraFn</a></li>
<li><a href="/en/sdk/api/types/encounters/decide-boss-fn">Encounters::DecideBossFn</a></li>
<li><a href="/en/sdk/api/types/encounters/decide-herald-fn">Encounters::DecideHeraldFn</a></li>
<li><a href="/en/sdk/api/types/game-rules/town-rule-callback">GameRules::TownRuleCallback</a></li>
<li><a href="/en/sdk/api/types/http/response-callback">Http::ResponseCallback</a></li>
<li><a href="/en/sdk/api/types/input/action-callback">Input::ActionCallback</a></li>
<li><a href="/en/sdk/api/types/input/key-listener-callback">Input::KeyListenerCallback</a></li>
<li><a href="/en/sdk/api/types/inventory/item-callback">Inventory::ItemCallback</a></li>
<li><a href="/en/sdk/api/types/inventory/item-policy-callback">Inventory::ItemPolicyCallback</a></li>
<li><a href="/en/sdk/api/types/item/native-item-edit-callback">Items::NativeItemEditCallback</a></li>
<li><a href="/en/sdk/api/types/item-interactions/item-interaction-callback">ItemInteractions::ItemInteractionCallback</a></li>
<li><a href="/en/sdk/api/types/lifecycle-events/character-created-callback">Lifecycle::CharacterCreatedCallback</a></li>
<li><a href="/en/sdk/api/types/lifecycle-events/data-tables-loaded-callback">Lifecycle::DataTablesLoadedCallback</a></li>
<li><a href="/en/sdk/api/types/lifecycle-events/gameplay-event-callback">Lifecycle::GameplayEventCallback</a></li>
<li><a href="/en/sdk/api/types/lifecycle-events/monster-death-callback">Lifecycle::MonsterDeathCallback</a></li>
<li><a href="/en/sdk/api/types/network/client-command-observer">Network::ClientCommandObserver</a></li>
<li><a href="/en/sdk/api/types/network/client-command-wrapper">Network::ClientCommandWrapper</a></li>
<li><a href="/en/sdk/api/types/network/client-message-callback">Network::ClientMessageCallback</a></li>
<li><a href="/en/sdk/api/types/network/connection-state-callback">Network::ConnectionStateCallback</a></li>
<li><a href="/en/sdk/api/types/network/host-message-callback">Network::HostMessageCallback</a></li>
<li><a href="/en/sdk/api/types/network/outgoing-client-command-wrapper">Network::OutgoingClientCommandWrapper</a></li>
<li><a href="/en/sdk/api/types/network/server-command-observer">Network::ServerCommandObserver</a></li>
<li><a href="/en/sdk/api/types/network/server-command-wrapper">Network::ServerCommandWrapper</a></li>
<li><a href="/en/sdk/api/types/overlay/frame-callback">Overlay::FrameCallback</a></li>
<li><a href="/en/sdk/api/types/plugin-communication/event-callback">PluginCommunication::EventCallback</a></li>
<li><a href="/en/sdk/api/types/plugin-communication/service-lease">PluginCommunication::ServiceLease</a></li>
<li><a href="/en/sdk/api/types/shared-events/ground-item-label-callback">SharedEvents::GroundItemLabelCallback</a></li>
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-callback">SharedEvents::ItemTooltipCallback</a></li>
<li><a href="/en/sdk/api/types/shared-events/item-tooltip-edit-callback">SharedEvents::ItemTooltipEditCallback</a></li>
<li><a href="/en/sdk/api/types/shared-events/ui-message-callback">SharedEvents::UiMessageCallback</a></li>
<li><a href="/en/sdk/api/types/stats/stat-rule-callback">Stats::StatRuleCallback</a></li>
<li><a href="/en/sdk/api/types/threads/callback">Threads::Callback</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/context">All types of D2RLPlugin/context.h</a></p>

