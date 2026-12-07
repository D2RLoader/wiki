---
title: Custom Tables
description: Plugin-owned TXT and BIN tables and their copied rows.
published: true
date: '2026-12-07T00:57:57.887Z'
tags: []
editor: markdown
dateCreated: '2026-12-07T00:57:57.887Z'
---

# Custom Tables

Use `CustomTableService` for plugin-owned Excel tables. The plugin does not need Fog or game pointers. Give the service a short table name, one or both banks, the row size, and the column list. V1 supports `Ascii`, `Byte`, `Word`, and `Dword`.

Custom TXT files use a strict tab-separated format. The first row is the header and must contain every registered column once. Every data row needs the same number of cells. The file must end with a line feed. Names and text use printable ASCII. A number is either empty, which means zero, or an unsigned decimal value that fits the column size. A file with only a header is a valid empty table. For an empty table, `getTableInfo` reports zero rows and `copyRows` accepts a null output with zero bytes. Blank rows or invalid cells reject the whole table before D2R reads it.

D2RCore adds the plugin id to the name. For example, plugin `charm-inv` and table `charminv` use these paths:

```text
RotW: data/global/excel/d2rloader/charm-inv/charminv.txt
Base: data/global/excel/base/d2rloader/charm-inv/charminv.txt
```

Register tables while the plugin loads. They begin in the `Staged` state. D2RCore activates them after the plugin loads, then reads or compiles them after D2R's normal tables. Each bank has its own state, row count, and revision. Call `getTableInfo`, allocate a local buffer, then call `copyRows` with that revision. If a reload happens between the two calls, `copyRows` returns `StaleRevision` without copying part of the table.

D2RCore manages row memory, BIN checks, TXT compilation, caching, reloads, and cleanup. The plugin receives only a handle and copied rows. A companion MPQ normally contains the default TXT. An active mod can replace the TXT or BIN at the same virtual path. `include/D2RLPlugin/custom_tables.h` lists the V1 limits and required `structSize` fields.

