---
name: tech-release-please-always-patch
title: always-bump-patch stays on one patch line
description: versioning always-bump-patch makes feat and breaking changes bump patch only
type: tech
category: ci
tags: [tech, ci, release]
related: ["[[tech-release-please-basics]]", "[[tech-release-please-pre1-minor]]", "[[feedback-never-auto-merge-release-please]]"]
sources: ["https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json"]
created: 2026-11-30
updated: 2026-11-30
timestamp: 2026-11-30T12:00:00Z
---

`versioning: always-bump-patch` bumps the patch number for every release, including `feat` and `feat!`. A 0.1 line stays 0.1.x.

Stricter than [[tech-release-please-pre1-minor]]: `bump-patch-for-minor-pre-major` still lets a breaking change become 0.2.0.

**How to apply:** Set it when the product must not leave the current minor. Pair the ship workflow with a tag filter such as `v0.1.*`. See [[tech-release-please-basics]].
