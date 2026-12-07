---
title: Boss and Herald modifiers
description: >-
  Choose the extra modifiers, auras, and tier damage bonus of Herald
  replacements and bosses.
published: true
date: '2026-12-07T00:57:59.613Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.613Z'
---

# Boss and Herald modifiers

Use `ModifierPolicy` from `encounters.h` to choose the extra modifiers, auras, and tier damage bonus for Herald replacements or naturally spawned bosses. The host applies these settings.

Only one encounter provider can be registered at a time. While a provider is registered, each other `registerProvider` call returns `Busy`, also a second call from the same plugin. If you have several encounter features, register one provider and make all their choices in its callbacks.

Put the policy in your decision's `modifiers` field and set the matching flag:

- `HeraldDecisionOverrideModifiers` replaces the usual random Herald modifiers and tier damage bonus for a Herald replacement.
- `BossDecisionApplyHeraldModifiers` applies the policy and Herald tier bonuses to a naturally spawned boss and its clones. This also works with zero clones.

## Choosing modifiers and auras

The two mask fields store allowed choices as bits: each bit is an on/off switch. `allowedModifierMask` uses the game's monster modifier IDs (MonUMod IDs). `allowedAuraMask` uses positions in `AuraSkillIds`, starting at zero, not skill IDs. Only bits listed in `SupportedModifierMask` and `SupportedAuraMask` are accepted.

For example, this policy requests one Aura Enchanted modifier with Might:

```cpp
D2RL::Encounters::ModifierPolicy policy{};
policy.allowedModifierMask = 1U << 30; // Modifier ID 30: Aura Enchanted.
policy.minModifiers = 1;
policy.maxModifiers = 1;
policy.allowedAuraMask = 1U << 0; // Position 0 in AuraSkillIds: Might (skill 98).
policy.minAuras = 1;
policy.maxAuras = 1;
```

`1U << n` turns on bit `n`. Combine choices with `|` to allow more than one. The example leaves `maxAuraLevel` and `damageBoostPercent` at zero.

## Counts and limits

- `minModifiers` and `maxModifiers` accept 0–9 added modifiers. `minAuras` and `maxAuras` accept 0–2 auras from Aura Enchanted. Each minimum must be no greater than its maximum.
- The game can add fewer than requested. Some modifiers cannot apply to every monster, existing modifiers use up space, and the allowed list may be too small.
- Allowing Aura Enchanted does not guarantee it will be chosen. Aura counts apply only when it is chosen. Setting `maxAuras` to zero prevents it from being chosen.
- `maxAuraLevel = 0` uses the game's normal aura-level formula, up to level 99. Values from 1–99 set the highest level an added aura can reach.
- `damageBoostPercent` accepts 0–10000. For example, `50` adds a 50% damage bonus. Zero disables only this bonus. Auras and other modifiers can still raise damage.

Existing modifiers and the boss's own skills, such as Duriel's Holy Freeze, stay in place. The aura count limits only auras added by this policy.

The loader copies the policy before using it. These settings stay active for that monster in the current game, even when its area unloads and loads again. Ordinary Heralds are unchanged. Naturally spawned bosses keep their boss status, boss loot, and experience.

## Choosing the auras yourself

Set `decideAura` in `ProviderRegistration` to choose the auras of a unique monster with Aura Enchanted. This needs plugin ABI 5. D2RLoader does not read `decideAura` from a plugin built for an older ABI.

The callback runs each time the game gives the monster its auras. This includes a Herald or boss with a `ModifierPolicy`, and a demon bound by Bind Demon. The game runs this again for the same monster, for example when a bound demon is loaded again. Use only the request to make your choice, for example a weighted roll from `request->seed`. Then the monster gets the same auras each time.

```cpp
static D2RL::Encounters::Result __cdecl DecideAura(const D2RL::PluginContext*, const D2RL::Encounters::AuraRequest* request,
	D2RL::Encounters::AuraDecision* decision, void*) noexcept {
	if ((request->flags & D2RL::Encounters::AuraRequestHerald) == 0) {
		return D2RL::Encounters::Result::Success; // Keep the game's auras.
	}

	const int32_t skillId = request->seed % 2 == 0 ? 122 : 123; // Fanaticism or Conviction.
	decision->auras[0] = { skillId, 10 };
	return D2RL::Encounters::Result::Success;
}
```

- `nativeAuras` holds the result of the game's rule, or of the policy when `flags` has `AuraRequestHasPolicy`. `decision->auras` starts with the same values.
- `auras[0]` is the main aura. `auras[1]` is the second aura, which the game gives only to a Herald or with a policy.
- Use `skillId = -1` for no aura. Otherwise use a Skills.txt row and a level from 1 to 99. If one aura is not valid, or the callback returns another result, the monster keeps `nativeAuras`.
- The callback runs with both values of `aura_enchanted_selection`. With `"3.1"`, `nativeAuras` holds the auras of the 3.1 rule, and `flags` never has `AuraRequestBound`, because 3.1 has no special auras for a bound demon. The default is `"3.2"`.

## Prime evil threat

Set `HeraldDecisionMarkPrimeEvil` in a Herald decision, or `BossDecisionMarkPrimeEvil` in a boss decision, to make the monster count as a prime evil for the prime evil threat rule. The boss mark also applies to its clones. The mark stays for the current game. It changes only the threat rule of D2RLoader, not other game code that reads the prime evil flag of MonStats.txt. This needs plugin ABI 5.

