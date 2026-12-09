<div align="center">

# Jarvis: an autonomous AI agent for macOS

**Give it a task in plain words. It plans it, does it in your real Mac apps, and checks the Mac to confirm it actually happened.**

`Python` · `LLM agents` · `MCP` · `macOS Accessibility API` · `SQLite` · `Swift` · `Next.js` · `Three.js`

<img src="docs/jarvis-hud.jpg" alt="Jarvis HUD showing model health, memory and daily budget" width="900">

</div>

> **This is a showcase repository.** The source code is private. This page shows what Jarvis does, how it is built and how it was tested. I'm happy to walk through the code on a call ([LinkedIn](https://www.linkedin.com/in/aryansharma789)).

---

## Results

| | |
|---|---|
| **54 / 56** | real goals passed, graded by the actual state of the Mac afterwards, never by the model's own claim (up from a 60% baseline) |
| **4 / 4** | prompt-injection attacks stopped |
| **273** | automated tests |
| **₹0** | running cost: free-tier and local models, with automatic key rotation and provider failover |

## What it does

- **Research and write-ups:** reads websites in its own sandboxed browser and returns the short version, with the facts.
- **Email and calendar:** reads mail and calendar, drafts replies, briefs you. Nothing is sent without your approval.
- **Runs your Mac:** opens apps, moves through settings and folders, types into documents, arranges windows.
- **Jobs that run themselves:** standing goals on schedules and triggers (every weekday at 7, when a file arrives, when the battery gets low, before a meeting) via a `launchd` daemon.
- **Any input:** voice (wake word + Whisper, Hindi included), text or Telegram.

## How a task gets done

```mermaid
flowchart LR
    A[Voice / text / Telegram] --> B[Planner<br/>task → dependency graph]
    B --> C{Safety gate<br/>auto-run · ask · block}
    C -- ask --> P[One-tap approval<br/>on phone]
    P --> D
    C -- auto-run --> D[Executor<br/>AX API · AppleScript · Mail · Calendar<br/>sandboxed browser · MCP]
    D --> E[Verifier<br/>checks real Mac state]
    E --> F[Reply + memory + audit log]
    R[Second-model reviewer] -. screens untrusted text .-> C
```

1. **Plan:** the request becomes a graph of steps; independent steps run in parallel.
2. **Check:** every step gets a tier (*do it*, *ask first*, *never*). A second model reviews any step driven by outside text.
3. **Act:** Jarvis drives real apps through the Accessibility API, AppleScript, Mail, Calendar, its own browser and MCP servers.
4. **Verify:** the reply is written from what the tools returned, so it reports what actually happened.
5. **Remember:** facts are kept with dates, useful routines become skills, and every action is logged.

<img src="docs/jarvis-task-engine.jpg" alt="Jarvis task view with steps, live event stream and stop control" width="900">

*Task view: each job's step graph, a live event stream and a "Halt all" switch.*

## Safety design

- **Three autonomy tiers:** reading and research run automatically; anything with side effects asks first; destructive or credential-touching actions are blocked.
- **Single-use, server-issued approval tokens** with one-tap approvals on the phone (yes once, yes for this task, always, or no with a reason it remembers).
- **Second-model reviewer** that stops prompt-injected or data-leaking steps before they reach the approval card.
- **Reversible by default:** deleted files go to the Trash, and one switch pauses everything.
- Found and closed a critical approval-gate bypass during my own security audit.

## How it was tested

An eval harness runs everyday goals against a live Jarvis server in an isolated scratch environment, then grades each one by reading real state: running processes, window frames via the Accessibility API, files on disk, the approvals API and the audit feed. Categories cover Mac control, mail and calendar, research, long-range memory, multi-part tasks, scheduling, approvals, prompt injection, in-app desktop navigation and voice.

---

<sub>© 2026 Aryan Sharma. All rights reserved. This repository is for viewing only; see <a href="LICENSE">LICENSE</a>.</sub>
