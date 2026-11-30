---
name: feedback-subagent-orchestration
title: Subagent orchestration convention
description: Main thread orchestrates; independent work runs in async subagents that report verified results
type: feedback
category: workflow
tags: [feedback, agents, orchestration]
aliases: []
related: []
sources: []
created: 2026-10-12
updated: 2026-10-14
timestamp: 2026-10-14T04:45:00Z
---

## Subagent orchestration convention
- Main thread (Hermes) stays in control and orchestrates tasks.
- Split independent work into parallel subagents that run **asynchronously**.
- Each subagent reports **verified progress/results** back to the main thread; no long narration in the turn.
- Long-running work runs in background/subagents/cron; reply with a one-line status, then deliver the result when done.
