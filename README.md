# Agent-Zero

Operational writeup and build journal for the local `Agent Zero` environment maintained under the `KnightBotAI` umbrella.

This repository is the project memory for the current local-first build:
- what was attempted
- what failed
- what was fixed
- what is currently true
- what still needs work

## Purpose

The local Agent Zero environment went through multiple rebuilds, model experiments, launcher rewrites, and policy hardening passes. This repo exists so the work stops living only in chat history and scattered local files.

This is not only a changelog. It is the operating record for:
- architecture decisions
- major milestones
- failure modes and lessons learned
- current runtime layout
- next recommended improvements

## Current Snapshot

As of March 10, 2026:
- `chat_model`: local vision model via `vLLM`
- `util_model`: separate local Heretic text model via `Ollama`
- `browser_model`: same separate Heretic text model via `Ollama`
- persistent Agent Zero state: `D:\AgentZero\usr`
- primary launcher: `C:\Users\TacIm\Documents\Sol\Run-AgentZero-vLLM-NsfwVision.ps1`

Start here:
- [Current State](docs/CURRENT_STATE.md)
- [Build Journal](docs/BUILD_JOURNAL.md)
- [Session Log](docs/SESSION_LOG.md)
- [Milestones](docs/MILESTONES.md)
- [Decision Log](docs/DECISION_LOG.md)
- [Operations Guide](docs/OPERATIONS.md)
- [Open Issues](docs/OPEN_ISSUES.md)
- [Runbooks](docs/RUNBOOKS)

## Repo Conventions

- Record major changes in [Build Journal](docs/BUILD_JOURNAL.md)
- Append notable working sessions to [Session Log](docs/SESSION_LOG.md)
- Update [Current State](docs/CURRENT_STATE.md) when the live stack changes
- Add notable architecture choices to [Decision Log](docs/DECISION_LOG.md)
- Use [Session Update Template](docs/templates/SESSION_UPDATE_TEMPLATE.md) for future entries

## Scope

This repo currently tracks the deployment and hardening story of the local Agent Zero stack. It does not yet mirror the upstream Agent Zero source tree.

That is intentional. Right now the highest-value artifact is an accurate operating record.
