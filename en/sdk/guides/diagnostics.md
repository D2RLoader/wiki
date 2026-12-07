---
title: Patch Diagnostics
description: Find changed executable bytes and the plugin that owns them.
published: true
date: '2026-12-07T00:57:59.107Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:59.107Z'
---

# Patch Diagnostics

`DiagnosticsService` compares expected bytes with the running game. A changed range is `Tracked` when it overlaps a plugin patch or hook known to D2RLoader. Otherwise it is `Untracked`. The result includes the change type, owner count, and plugin id when there is one known owner.

D2RLoader can change native function bytes before plugins load. Other plugins can also change them. If expected bytes differ, identify the live code before calling or hooking it. `DiagnosticsService` can identify tracked plugin changes. An executable address alone does not prove the function's behavior or that a hook can safely call through to it.

Use `enumerateModificationRanges` when you need the exact changed parts. The first call asks for the number of entries. The next call fills the buffer. If the number grows between calls, `BufferTooSmall` asks the plugin to resize the buffer and try again.

```cpp
if (!D2RL::HasDiagnosticsServiceField(
		diagnostics, D2RL::DiagnosticsServiceEnumerateModificationRangesFieldEnd)) {
	return false;
}

const uint8_t expected[] { 0x48, 0x89, 0x5C, 0x24, 0x08 };
const D2RL::Diagnostics::HookQuery query {
	.structSize   = D2RL::Diagnostics::HookQuerySize,
	.rva          = 0x00123456,
	.expected     = expected,
	.expectedSize = sizeof(expected),
};

std::vector<D2RL::Diagnostics::ModificationRange> ranges;
uint32_t rangeCount = 0;
auto result = diagnostics->enumerateModificationRanges(
	context, &query, nullptr, 0, &rangeCount);
while (result == D2RL::Diagnostics::Result::BufferTooSmall) {
	ranges.resize(rangeCount);
	result = diagnostics->enumerateModificationRanges(
		context, &query, ranges.data(), static_cast<uint32_t>(ranges.size()), &rangeCount);
}
if (result != D2RL::Diagnostics::Result::Success) {
	return false;
}
ranges.resize(rangeCount);
```

Each tracked entry names one known patch or hook and its owner. An untracked entry covers changed bytes with no known owner. `callThrough` is `Yes` only for a loader-managed inline hook with a working pointer to the original function. It is `No` when that hook has no working pointer. Byte patches and unknown changes report `Unknown`.

Before you hook or call a native function that another plugin may also hook, `D2RL::CheckExpectedBytesOrCallThrough(context, rva, expected, size)` returns true when the bytes are unchanged or when every change is a D2RLoader-managed inline hook that still calls the original function.

