---
title: ServiceId
description: Identifies the service table that a plugin requests from D2RLoader.
published: true
date: '2026-12-06T23:09:15.315Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:09:15.315Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/services.h</span></div>

<p>These numeric IDs are permanent parts of the ABI. D2RLoader can supply a table only if it implements that version.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Lifecycle</span></td><td>1</td><td>Selects LifecycleService for lifecycle event listeners.</td></tr>
<tr><td><span class="d2rl-type">Resource</span></td><td>2</td><td>Selects ResourceService for registering files from memory.</td></tr>
<tr><td><span class="d2rl-type">CustomTable</span></td><td>3</td><td>Selects CustomTableService for registering plugin data tables.</td></tr>
<tr><td><span class="d2rl-type">Panel</span></td><td>4</td><td>Selects PanelService for registering and controlling UI panels.</td></tr>
<tr><td><span class="d2rl-type">Inventory</span></td><td>5</td><td>Selects InventoryService for inventory and player page operations.</td></tr>
<tr><td><span class="d2rl-type">Network</span></td><td>6</td><td>Selects NetworkService for game networking operations.</td></tr>
<tr><td><span class="d2rl-type">Input</span></td><td>7</td><td>Selects InputService for input actions and key listeners.</td></tr>
<tr><td><span class="d2rl-type">DataTable</span></td><td>8</td><td>Selects DataTableService for inspecting game data tables.</td></tr>
<tr><td><span class="d2rl-type">SharedEvent</span></td><td>9</td><td>Selects SharedEventService for registering shared event listeners.</td></tr>
<tr><td><span class="d2rl-type">Diagnostics</span></td><td>10</td><td>Selects DiagnosticsService for inspecting the running image and its modifications.</td></tr>
<tr><td><span class="d2rl-type">GameRule</span></td><td>11</td><td>Selects GameRuleService for querying limits and registering town rules.</td></tr>
<tr><td><span class="d2rl-type">Widget</span></td><td>12</td><td>Selects WidgetService for finding and controlling UI widgets.</td></tr>
<tr><td><span class="d2rl-type">Thread</span></td><td>13</td><td>Selects ThreadService for checking threads and scheduling work.</td></tr>
<tr><td><span class="d2rl-type">Localization</span></td><td>14</td><td>Selects LocalizationService for looking up localized text.</td></tr>
<tr><td><span class="d2rl-type">Item</span></td><td>15</td><td>Selects ItemService for item queries and operations.</td></tr>
<tr><td><span class="d2rl-type">Http</span></td><td>16</td><td>Selects HttpService for sending and canceling HTTP requests.</td></tr>
<tr><td><span class="d2rl-type">ItemInteraction</span></td><td>17</td><td>Selects ItemInteractionService for extending item interactions.</td></tr>
<tr><td><span class="d2rl-type">Encounter</span></td><td>18</td><td>Selects EncounterService for extending game encounters.</td></tr>
<tr><td><span class="d2rl-type">Mutation</span></td><td>19</td><td>Selects MutationService for staging and applying patches and hooks in a transaction. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
<tr><td><span class="d2rl-type">Overlay</span></td><td>20</td><td>Selects OverlayService for drawing overlays. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
<tr><td><span class="d2rl-type">PluginCommunication</span></td><td>21</td><td>Selects PluginCommunicationService for exchanging interfaces and messages between plugins. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
<tr><td><span class="d2rl-type">ChatCommand</span></td><td>22</td><td>Selects ChatCommandService for registering commands entered in chat. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-type">Combat</span></td><td>23</td><td>Selects CombatService for registering combat listeners. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
<tr><td><span class="d2rl-type">Stat</span></td><td>24</td><td>Selects StatService for reading and changing unit stats. <span class="d2rl-since">Since SDK 0.4.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/plugin-api/query-service">PluginApi.queryService</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/services">All types of D2RLPlugin/services.h</a></p>

