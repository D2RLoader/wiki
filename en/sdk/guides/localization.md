---
title: Localization
description: Read the active UTF-8 text of a string id or key.
published: true
date: '2026-12-07T00:57:59.542Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:28.733Z'
---

# Localization

`LocalizationService` copies active UTF-8 text by key. A local key such as `Title` belongs to the calling plugin. Use `d2r:strCancel` to read native game text, or `d2rloader:D2RLoaderSettingsGeneral` to read loader text. Numeric lookup accepts original game IDs only. The service version is 2. Call once with a null or small output buffer to get `BufferTooSmall` and the required byte count, then call again with that size. The count includes the trailing null byte.

