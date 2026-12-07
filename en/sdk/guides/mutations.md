---
title: Atomic Patch Transactions
description: >-
  Apply byte patches, relative calls or jumps, and inline hooks as one checked
  group.
published: true
date: '2026-12-07T00:57:59.200Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.200Z'
---

# Atomic Patch Transactions

`MutationService` groups byte patches, relative calls or jumps, and inline hooks into one transaction. Staging only copies the request. It does not change game memory. `commit` first checks every address, expected byte range, overlap, hook target, and call-through pointer. It then applies the complete group. If a later step fails, D2RLoader restores the earlier changes.

```cpp
const D2RL::MutationService* mutations = nullptr;
if (context->QueryService(&mutations) != D2RL::ServiceQueryResult::Success
	|| !D2RL::HasMutationServiceField(mutations, D2RL::MutationServiceRequiredSize)) {
	return false;
}

D2RL::Mutations::TransactionHandle transaction = 0;
if (mutations->beginTransaction(context, &transaction) != D2RL::Mutations::Result::Success) {
	return false;
}

const uint8_t expected[] { 0x74, 0x05 };
const uint8_t replacement[] { 0x90, 0x90 };
const D2RL::Mutations::BytePatchRequest patch {
	.structSize   = D2RL::Mutations::BytePatchRequestSize,
	.rva          = 0x00123456,
	.expected     = expected,
	.expectedSize = sizeof(expected),
	.bytes        = replacement,
	.size         = sizeof(replacement),
};
D2RL::Mutations::OperationHandle operation = 0;
if (mutations->stageBytePatch(context, transaction, &patch, &operation) != D2RL::Mutations::Result::Success) {
	mutations->cancelTransaction(context, transaction);
	return false;
}

D2RL::Mutations::CommitResult result {
	.structSize = D2RL::Mutations::CommitResultSize,
};
if (mutations->commit(context, transaction, &result) != D2RL::Mutations::Result::Success) {
	mutations->cancelTransaction(context, transaction);
	return false;
}
```

The service copies `expected` and `replacement` during the staging call, so the arrays may be local variables. Each byte patch must have matching expected and replacement sizes. A relative call or jump needs at least 5 bytes. A transaction cannot overlap another staged operation or an existing loader-tracked patch.

The source and target of a relative call or jump must both be RVAs inside the loaded D2R.exe image. This rule applies to `PluginContext::PatchCallRel32`, `PluginContext::PatchJmpRel32`, and `MutationService::stageRel32Patch`. For example, code at the game module base plus `0x2000` has target RVA `0x2000`. A function in a plugin DLL or a `VirtualAlloc` relay is not a valid target. D2RLoader 1.3.1 checks this range and rejects targets outside the image.

To send a relative call or jump to code outside the image, stage a relay first. `stageRelay` reserves one 16-byte slot in the `.relays` section of the image and returns its RVA. The slot jumps to your target. Use the relay RVA as the target of `stageRel32Patch` in the same transaction:

```cpp
if (!D2RL::HasMutationServiceField(mutations, D2RL::MutationServiceStageRelayFieldEnd)) {
	return false; // This D2RLoader has no relays.
}

const D2RL::Mutations::RelayRequest relay {
	.structSize = D2RL::Mutations::RelayRequestSize,
	.target     = reinterpret_cast<void*>(&MyDetour),
};
D2RL::Mutations::OperationHandle relayOperation = 0;
uint64_t                         relayRva       = 0;
if (mutations->stageRelay(context, transaction, &relay, &relayOperation, &relayRva) != D2RL::Mutations::Result::Success) {
	mutations->cancelTransaction(context, transaction);
	return false;
}

const uint8_t expectedCall[] { 0xE8, 0x10, 0x20, 0x30, 0x00 };
const D2RL::Mutations::Rel32PatchRequest call {
	.structSize   = D2RL::Mutations::Rel32PatchRequestSize,
	.rva          = 0x00123456,
	.expected     = expectedCall,
	.expectedSize = sizeof(expectedCall),
	.kind         = D2RL::Rel32PatchKind::Call,
	.targetRva    = relayRva,
	.size         = sizeof(expectedCall),
};
// Stage the call, then commit as shown above.
```

The target must be committed executable memory, for example a function in your plugin DLL. Otherwise `stageRelay` returns `InvalidArgument`. It returns `Unsupported` when the image has no relay section, and `Unavailable` when the plugin already used 256 relays in this load or the section is full. A relay that was written counts toward the 256 also after a rollback, until the plugin loads again. Commit writes the relay slots before the patches that use them.

A relative target inside the relay section must be the start of your own slot. The slot must come from the same transaction or from a transaction that is still committed. Any other target, for example a slot of another plugin or a free slot, fails at commit with `InvalidArgument` and `InvalidRange`, and no bytes change. No other patch or hook can write inside the relay section. `PluginContext::PatchCallRel32` and `PluginContext::PatchJmpRel32` refuse relay targets.

`cancelTransaction` frees a relay that was not written. A written relay keeps its bytes after rollback or unload, because a thread can still run through it. D2RLoader never gives that slot out again.

Inline hooks require `PluginFlags::NativeHooks`. Keep the operation handle from `stageInlineHook`, then call `getInlineHookOriginal` after commit succeeds. This is the call-through trampoline, which lets the hook call the original function. D2RLoader does not publish it during a partly completed commit. An inline hook at a function entry receives calls from every caller. If you replace a patch at one call site with a function hook, account for the other callers too.

`CommitResult::operation` identifies the operation that failed. The `OriginalStateRestored` flag confirms that no part of the transaction remains active. `cancelTransaction` discards a transaction that did not commit. A successful transaction stays active until the plugin unloads, when D2RLoader restores its patches and removes its hooks.

If commit returns `RollbackFailed`, call `cancelTransaction` once more. It makes another restore attempt. D2RLoader also retries cleanup when the plugin unloads.

Commit uses one loader lock so loader-managed patches cannot race with one another. It does not pause every game thread for the whole operation. Game code running at the same moment may briefly see the changes being applied.

