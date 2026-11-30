---
name: project-anyrouter-ios-testflight
title: AnyRouter iOS TestFlight is a v0.1 tag
description: AnyRouterHQ/AnyRouterApp uploads TestFlight only from v0.1.* tags cut by release-please
type: project
category: release
tags: [project, release, ci, anyrouter]
related: ["[[project-anyrouter]]", "[[tech-release-please-always-patch]]", "[[feedback-never-auto-merge-release-please]]", "[[reference-gh-actions-token-merge-no-workflows]]"]
created: 2026-11-30
updated: 2026-11-30
timestamp: 2026-11-30T12:00:00Z
---

Public repo `AnyRouterHQ/AnyRouterApp` does not upload TestFlight on a green `main` build. release-please opens `chore(main): release 0.1.x` from `feat` and `fix` on main. [[tech-release-please-always-patch]] keeps the line on 0.1. A person merges that pull request ([[feedback-never-auto-merge-release-please]]). The same job then dispatches TestFlight, because a `GITHUB_TOKEN` tag does not start other workflows ([[reference-gh-actions-token-merge-no-workflows]]).

**Why:** A green commit is a test run. Shipping is the release pull request.
**How to apply:** Do not merge `chore(main): release *` and do not push `v0.1.*`. Squash titles must be conventional commits or release-please ignores them.
