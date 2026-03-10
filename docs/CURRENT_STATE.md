# Current State

## Overview

This file describes the live local Agent Zero environment as it currently exists, not a hypothetical target state.

## Runtime Architecture

### Chat lane

- Provider: OpenAI-compatible local endpoint
- Runtime: `vLLM`
- Model name: `nsfwvision-q3vl8b`
- API base: `http://host.docker.internal:8000/v1`
- Context length: `32768`
- Vision enabled: `true`

### Utility lane

- Provider: OpenAI-compatible local endpoint
- Runtime: `Ollama`
- Model name: `heretic-util:latest`
- API base: `http://host.docker.internal:11434/v1`
- Context length: `16384`
- Vision enabled: `false`

### Browser lane

- Provider: OpenAI-compatible local endpoint
- Runtime: `Ollama`
- Model name: `heretic-util:latest`
- API base: `http://host.docker.internal:11434/v1`
- Vision enabled: `false`

## Persistent State

- Host state path: `D:\AgentZero\usr`
- Container state path: `/a0/usr`
- Agent work directory inside container: `/a0/usr/workdir`

## Primary Launcher

- Script: `C:\Users\TacIm\Documents\Sol\Run-AgentZero-vLLM-NsfwVision.ps1`

What it currently does:
- ensures Docker is available
- ensures the `vllm-nsfwvision` container is running
- ensures the `ollama-heretic` container is running
- waits for both endpoints to become ready
- ensures the `heretic-util` Ollama model exists
- recreates `agent-zero`
- waits for the UI before opening it

## Agent Profile Hardening

Live main profile:
- persisted file: `D:\AgentZero\usr\agents\agent0\agent.json`

Live Hacker subordinate overrides:
- `D:\AgentZero\usr\agents\hacker\agent.json`
- `D:\AgentZero\usr\agents\hacker\prompts\agent.system.main.role.md`
- `D:\AgentZero\usr\agents\hacker\prompts\agent.system.main.tips.md`

The active guardrails now enforce:
- user directives are authoritative
- no repeated identical payloads
- one short command per step
- venv-first only for actual Python-native tools
- environment boundaries between tools
- upstream verification before OSINT/security installs
- no `document_query` on GitHub repo landing pages for install research
- no filler like “waiting on researcher”
- no automatic time/date readback
- no success claim without post-install verification
- accurate reporting of install method:
  - distro package
  - standalone binary/release
  - local Python environment

## Tooling State

### SpiderFoot

- lives in its own source/workdir
- must run from its own `.venv`
- unrelated tools must not be installed into SpiderFoot’s environment

### theHarvester

- bad PyPI stub install was removed
- official upstream repo install path was used
- verified working CLI from the proper local tool environment

### Amass

- fake `pip install amass` path was removed
- replaced with official OWASP Amass release binary under `/a0/usr/workdir/amass`

### FOCA

- classified as Windows-only
- not a Linux `dotnet run` target
- not a Python `.venv` target
- for Linux-side metadata extraction, current substitutes are:
  - `exiftool`
  - `metagoofil`

### exiftool

- installed via Kali `apt`
- available as a distro package install

### metagoofil

- installed via Kali `apt`
- available as a distro package install

## Known Operating Constraints

- The main vision server consumes enough VRAM that a second local `vLLM` server is not a practical parallel add in the current configuration.
- Heavy file churn on Windows-mounted paths in WSL/container contexts is slower than Linux-native storage.
- Delegation behavior is improved but not yet consistently aggressive.

## What “healthy” currently means

The environment is considered healthy when:
- Agent Zero UI loads on `http://127.0.0.1:32772/`
- chat lane responds on `:8000`
- utility/browser lane responds on `:11434`
- no automatic time-readback appears
- install tasks verify upstream before acting
- Zero does not force non-Python tools into Python venvs
