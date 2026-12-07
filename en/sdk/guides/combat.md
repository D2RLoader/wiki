---
title: Combat Rules
description: >-
  Change Crushing Blow, timed states, item effects, procs, reflected damage,
  skill costs, and damage with CombatService listeners.
published: true
date: '2026-12-07T00:57:57.144Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.144Z'
---

# Combat Rules

On D2RLoader 1.4.0, a plugin can query `CombatService` to change combat rules. The listeners run where the game logic runs: in a single-player game, in the host of a multiplayer game, and in the headless server. A multiplayer client that does not host the game does not run them.

- A Crushing Blow listener receives each Crushing Blow proc. This covers the Crushing Blow item stat, Mirrored Blades, and native callers of the shared Crushing Blow function. The event has the attacker, the target, the final divisor, the target's life, its physical resistance, and the life that the retail rule removes (`nativeDamage`). Set `damage` to the life to remove. Life uses the game's 8.8 fixed-point format, so 256 is one hit point. Zero cancels the proc. D2RLoader writes the life, marks a kill, and shows the proc overlay.
- A timed state listener receives each timed state, for example Open Wounds (state 62), Slow from items (state 24), curses, and skill states. Set `stateId` in the listener to one state, or to `AnyState`. The listener runs after the curse resistance checks. It can change `value` and `duration` (in frames, 25 frames are one second) and select an `action`:
  - `Native` keeps the retail rule. The same skill and level refresh the duration and keep the state, a lower level is rejected, and anything else replaces the state. A refresh also writes a changed `value`.
  - `Reject` does not apply the state.
  - `UpdateExisting` writes `value` and `duration` into the existing state. A zero `duration` keeps the existing expiry. `existingValue` and `existingFramesLeft` describe that state.
  - `ReplaceExisting` removes the existing state and creates a new one.

  The listener also receives the fire and poison damage over time of each attack, skill, and item, with `origin` set to `Burn` (state 115) or `Poison` (state 2). Then `value` is the damage per frame as a positive number in the 8.8 life format, and `existingValue` is the damage of the existing burn or poison. With `Native`, the game refreshes the existing state only when the new damage is at least the existing damage. `UpdateExisting` also writes a lower damage. A `value` or `duration` of zero or less applies nothing. Poison sends its skill id and level, and burn sends 0. When poison stacks (the `canstack` column of `States.txt`), the existing state is the poison of the same source.

  From D2RLoader 1.4.1, the event also has these fields. Check `HasTimedStateEventField(event, TimedStateEventRootOwnerFieldEnd)` before you use them:
  - `difficulty`: 0 Normal, 1 Nightmare, 2 Hell.
  - `existingLevel`: the level of the existing state, or 0 without one.
  - `sourceRootOwner` and `sourceRootOwnerUnit`: the unit at the top of the source's owner chain. A missile goes to the unit that fired it, and a summon, a minion, or a hireling goes to its owner. For example, the missile of a Necromancer's skeleton mage gives the Necromancer. A source without an owner is its own root owner.

  A listener can also change `level`, and the state keeps it. A plugin can store a count there, for example the number of stacked hits. With `Native`, the game compares the new level with `existingLevel`: the same level refreshes, a lower level is rejected, and a higher level replaces the state. So a plugin that stores a count usually selects `UpdateExisting`. Burn and poison ignore a changed level, because the game finds a poison stack by its level. An older D2RLoader ignores a changed level too.

  ```cpp
  // Open Wounds from a player or a player's summon stacks up to three hits.
  static void __cdecl StackOpenWounds(const D2RL::PluginContext*, D2RL::Combat::TimedStateEvent* event, void*) noexcept {
      if (!D2RL::Combat::HasTimedStateEventField(event, D2RL::Combat::TimedStateEventRootOwnerFieldEnd)) return;
      if (event->sourceRootOwner.type != D2RL::Lifecycle::UnitType::Player) return;
      if (event->hasExisting == 0) {
          event->level = 1;
          return;
      }

      if (event->existingLevel < 3) {
          event->value = event->existingValue + event->value;
          event->level = event->existingLevel + 1;
      } else {
          event->value = event->existingValue;
          event->level = event->existingLevel;
      }
      event->action = D2RL::Combat::StateAction::UpdateExisting;
  }
  ```
- An item effect listener runs before an effect handler of the game runs. Item stats select these handlers in the `itemeventfunc1` and `itemeventfunc2` columns of `ItemStatCost.txt`, and skills use the same handlers. Set `handler` in the listener to one handler (1 to 40), or to `AnyHandler`. For an item stat, `argument` is the stat key: the stat id in bits 32 to 47 and the layer in the low 32 bits. Select `Skip` to stop the handler. Mirrored Blades replaces handler 16 (Crushing Blow) with its own rule, and that rule also sends the event with handler 16.
- A proc cast listener receives each item skill proc: handler 20 (on hit or attack), 21 (when struck), and 30 (on death). It gets two calls for one proc. The first call comes after a successful roll, before the cast, with `result` set to `Pending`. Select `Cancel` to stop the cast. The second call comes after the cast, with `Cast`, `Failed`, or `Cancelled`, and D2RLoader ignores changes in it. Every listener gets the second call. `caster` is the unit that casts: the owner of the item stat, or the target for a skill with `ItemTgtDo`. `gameFrame` is the current game frame. `Cast` means that the skill setup and its start handlers ran. A skill that starts and then has no effect still counts as `Cast`.
- A reflected damage listener receives the damage that an item stat returns to the attacker: handler 6 (physical), 10 (lightning), 11 (fire), and 12 (cold). It can set `damage` (8.8 fixed point, so 256 is one point of life), `duration` (the cold length in frames, used only for handler 12), and `resultFlags`, the damage result flags that the game applies the damage with. When `damage` is zero or less after the listeners, the game applies no damage. The retail flags are `NativeReflectedResultFlags` (0x4021). A flags value above 0xFFFF is invalid.
- A skill cost listener receives the cost of each skill that a player casts, in two phases: `Check` (before the skill starts) and `Payment`. It can set `cost` (8.8 fixed point, so 256 is one point) and `resourceStat` (6 for life, 8 for mana). Use the same rule in both phases, so that the check and the payment agree. In the `Payment` phase, `Handled` tells D2RLoader that the plugin pays the cost itself. A life cost needs more life than the cost, except with Blood Mana, where the retail Blood Mana rule pays it. Charged item skills send no event. The client checks the cost for its skill display with its own code, so a plugin that moves a cost from mana to life must also handle that display.
- A damage listener receives each damage type of a hit (physical, fire, lightning, cold, magic, and poison) after the game applied resistance and absorb, and before the game adds the types into the total damage of the hit. A type sends an event only when it has damage above zero before resistance, so a listener also sees a hit on an immune target. `baseDamage` is the amount before resistance. Set `damage` (8.8 fixed point) to the amount that the game uses for this type. A negative value counts as zero. For a missile hit, `attacker` is the missile.

Listeners run on the game thread, highest `priority` first, then in registration order. Each listener sees the changes of the listeners before it. A listener that sets nonzero Crushing Blow damage to zero, or selects `Reject`, `Skip`, `Cancel`, or `Handled`, stops the chain. If a listener faults, D2RLoader ignores its changes and logs the fault. The `game` and unit pointers in an event are valid only during the callback. D2RLoader removes the listeners when the plugin unloads.

This listener limits Crushing Blow on players to 50 life:

```cpp
static void __cdecl Limit(const D2RL::PluginContext*, D2RL::Combat::CrushingBlowEvent* event, void*) noexcept {
	if (event->target.type == D2RL::Lifecycle::UnitType::Player && event->damage > 50 * 256) event->damage = 50 * 256;
}
```

The [combat sample](https://github.com/D2RLoader/PluginSDK/blob/master/examples/combat/combat_sample_plugin.cpp) also gives item skill procs a cooldown of one second for each caster and skill. The cooldown starts only when the cast happened.

