---
title: Game Rules
description: >-
  Read the final socket, stack, and skill rules of the current game, and the
  town rules.
published: true
date: '2026-12-07T00:57:59.287Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.287Z'
---

# Game Rules

`GameRuleService` returns the rules used by the current game: maximum sockets, maximum stack size, skill cap, and whether a player can spend a skill point. The skill check does not spend the point. Read item and skill limits from a UI or queued game callback. `canAllocateSkill` needs a game callback.

## Town Rules

A plugin can add town levels and choose the town where a player arrives. Check `HasGameRuleServiceField` with `GameRuleServiceUnregisterTownRuleFieldEnd` before you use these fields.

`registerTownLevel` makes a level a town. Each game check that asks whether a level is a town then returns true for it. Call it only while the plugin loads. A stock town (1, 40, 75, 103, 109) returns `Success` and changes nothing. The level stays a town until each plugin that registered it unloads.

A town rule chooses the arrival town of one act. The game asks for it in four places: a restart, a player's town portal, a Portal Shrine, and a preset blue portal. The rules run one time for each arrival, highest `priority` first, then in registration order. Each rule sees the `town` of the rule before it, or `defaultTown` for the first rule. Later questions about the same act during that arrival get the same town.

- `act` is zero-based. `sourceLevelId` is the level where the player is. For a preset blue portal, it is the level of the portal object.
- `player` is `InvalidPlayerHandle` for a preset blue portal.
- Set `town` to a stock town or a registered town of the same act. Another value gives `defaultTown`, and D2RLoader logs one warning for the rule.
- Rules run inline on the game server thread. Do not start game actions from a rule. If a rule faults, D2RLoader ignores its change and logs the fault.

D2RLoader removes the rules and the town levels when the plugin unloads.

This plugin makes the Cold Plains (level 3) the town of act 1:

```cpp
static void __cdecl ChooseColdPlains(const D2RL::PluginContext*, D2RL::GameRules::TownRuleEvent* event, void*) noexcept {
	if (event->act == 0) event->town = 3;
}

rules->registerTownLevel(context, 3);
const D2RL::GameRules::TownRule rule {
	.structSize = D2RL::GameRules::TownRuleSize,
	.callback   = ChooseColdPlains,
};
D2RL::GameRules::TownRuleHandle handle = 0;
rules->registerTownRule(context, &rule, &handle);
```

