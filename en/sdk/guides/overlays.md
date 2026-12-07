---
title: Display-only Overlays
description: Draw lines, rectangles, and text after the game UI.
published: true
date: '2026-12-07T00:57:57.602Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.602Z'
---

# Display-only Overlays

`OverlayService` draws simple information after the normal game UI. The loader decides when drawing runs and owns the drawing state. A plugin receives a canvas handle instead of low-level ImGui, DirectX, or graphics device pointers.

Register a frame callback while the plugin loads. Drawing calls are valid only inside that callback and on the same thread. Coordinates start at the top-left corner of the screen. Colors use values from `0.0` to `1.0` for red, green, blue, and alpha.

```cpp
static const D2RL::OverlayService* overlay = nullptr;

static void __cdecl DrawOverlay(
	const D2RL::PluginContext* context,
	const D2RL::Overlay::Frame* frame,
	void*) noexcept {
	const D2RL::Overlay::LineRequest line {
		.structSize = D2RL::Overlay::LineRequestSize,
		.canvas     = frame->canvas,
		.start      = { 20.0F, 20.0F },
		.end        = { 220.0F, 20.0F },
		.color      = { 1.0F, 0.8F, 0.2F, 1.0F },
		.thickness  = 2.0F,
	};
	(void)overlay->drawLine(context, &line);
}

static bool RegisterOverlay(const D2RL::PluginContext* context) noexcept {
	if (context->QueryService(&overlay) != D2RL::ServiceQueryResult::Success
		|| !D2RL::HasOverlayServiceField(overlay, D2RL::OverlayServiceRequiredSize)) {
		return false;
	}

	const D2RL::Overlay::CallbackRegistration registration {
		.structSize = D2RL::Overlay::CallbackRegistrationSize,
		.phase      = D2RL::Overlay::Phase::AfterGameUi,
		.priority   = 0,
		.callback   = DrawOverlay,
	};
	D2RL::Overlay::CallbackHandle handle = D2RL::Overlay::InvalidCallbackHandle;
	return overlay->registerFrameCallback(context, &registration, &handle)
		== D2RL::Overlay::Result::Success;
}
```

Higher priority callbacks run first. Equal priorities use registration order. The loader removes callbacks when their plugin unloads and restores clip state after every callback. This also happens when a callback fails. The V1 service cannot capture mouse, keyboard, or controller input. It also does not support images, custom shaders, or plugin-owned graphics resources. The loader handles graphics device changes itself.

