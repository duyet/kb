---
name: project-scaleofuniverse
title: Scale of the Universe
description: Static length scale from the Planck length to 10^27 m at scaleofuniverse.duyet.net
type: project
category: web
tags: [project, duyet, web]
related: ["[[user-duyet-infra-cloudflare]]", "[[user-duyet-web-presence]]"]
sources: ["https://scaleofuniverse.duyet.net", "https://github.com/duyet/scaleofuniverse"]
created: 2026-12-01
updated: 2026-12-01
timestamp: 2026-12-01T13:30:00Z
---

https://scaleofuniverse.duyet.net — static canvas site (no build). Source is [duyet/scaleofuniverse](https://github.com/duyet/scaleofuniverse), not [[project-monorepo]].

Cloudflare Pages project `duyet-scaleofuniverse`, production branch `main`. Hostname is a proxied CNAME to `duyet-scaleofuniverse.pages.dev`.

**Why:** Lengths run from the Planck length to just under 10^27 m, with the observable universe as the largest object.

**How to apply:** Redeploy the project directory with `wrangler pages deploy . --project-name=duyet-scaleofuniverse --branch=main --commit-dirty=true`. Do not fold it into the monorepo deploy matrix.
