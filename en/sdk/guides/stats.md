---
title: Stat Rules
description: Change stat values and stat rules with StatService.
published: true
date: '2026-12-07T00:57:57.262Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.262Z'
---

# Stat Rules

On D2RLoader 1.4.0, a plugin can query `StatService` to change the effective value of a stat. The effective value is the value that the game uses: the base value of the unit, plus items, states, skills, and the calculations of `ItemStatCost.txt`. A rule does not change the base value, and the saved character does not change.

A rule belongs to one stat id (a row of `ItemStatCost.txt`). When the game calculates that stat for a player or a monster, it calls the rule with the result of its own calculation in `nativeValue`. Set `value` to the effective value that the unit gets. The game stores the result, so each later read of the stat returns it with no callback. A rule never runs for the stats of an item, because the game adds the stats of an item to the unit that has it.

- `unitMask` selects `RulePlayers`, `RuleMonsters`, or both. Zero selects both.
- `dependencies` lists up to 8 other stats that the rule reads. When one of them changes on the unit, D2RLoader calculates the ruled stat again. A rule can read a stat with `readUnitStat`. With `Base` or `Effective`, it returns the stored value and never starts a calculation. With `Native`, it returns the game's own result without the plugin rules of that stat, the same value as `nativeValue` in a rule. It calculates that value at each call and changes nothing.
- For a condition that is not a stat, for example a state or an area, call `refreshUnitStat` on the game thread that owns the unit. It calculates every layer of the stat again. Do not call it from a rule.
- `layer` is the stat layer, for example the skill id of a skill stat, and 0 for most stats. A rule runs for each layer that the game calculates.

Rules run highest `priority` first, then in registration order. Each rule sees the `value` of the rule before it. If a rule faults, D2RLoader ignores its change and logs the fault. `ownerUnit` is valid only during the callback. Do not change stats or start game actions from a rule.

Rules run in each process that calculates the stat. This includes a multiplayer client, which calculates the stats of its units for its own display. `StatRuleClientUnit` in `flags` marks such a client copy. Each side of a multiplayer game must run the plugin, or the client shows other values than the host uses.

D2RLoader removes the rules when the plugin unloads. A stat gets its normal value at its next calculation, for example when an item or a state changes.

This rule locks the maximum life (stat 7) of each player at 1. Life uses the game's 8.8 fixed-point format, so 256 is one hit point:

```cpp
static void __cdecl LockMaxLife(const D2RL::PluginContext*, D2RL::Stats::StatRuleEvent* event, void*) noexcept {
	event->value = 256;
}

const D2RL::Stats::StatRule rule {
	.structSize = D2RL::Stats::StatRuleSize,
	.statId     = 7,
	.unitMask   = D2RL::Stats::RulePlayers,
	.callback   = LockMaxLife,
};
D2RL::Stats::RuleHandle handle = D2RL::Stats::InvalidHandle;
stats->registerStatRule(context, &rule, &handle);
```

The game limits the current life to the new maximum. The [stats sample](https://github.com/D2RLoader/PluginSDK/blob/master/examples/stats/stats_sample_plugin.cpp) has the full plugin.

`setUnitStat` sets the base value of one stat layer, as the game does when it changes a stat itself. The effective value and the stats that depend on it change, rules run, and the game sends the change to the players. Call it only on the game thread and only for a unit of the game server. Another thread or a rule gets `Unavailable`, a client copy of a unit gets `Unsupported`, and the unit does not change. A stat that the game saves with the character, for example strength (stat 0), is saved with the new value:

```cpp
stats->setUnitStat(context, player, 0, 0, 50);
```

