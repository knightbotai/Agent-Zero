# Operations Guide

## Primary Local Paths

- project memory repo: `C:\Users\TacIm\Documents\GitHub\Agent-Zero`
- main launcher: `C:\Users\TacIm\Documents\Sol\Run-AgentZero-vLLM-NsfwVision.ps1`
- persistent Agent Zero state: `D:\AgentZero\usr`

## Core Containers

Expected runtime shape:
- `agent-zero`
- `vllm-nsfwvision`
- `ollama-heretic`

## Expected Ports

- Agent Zero UI: `32772`
- chat model endpoint: `8000`
- utility/browser model endpoint: `11434`

## Normal Bring-Up

Use:

```powershell
C:\Users\TacIm\Documents\Sol\Run-AgentZero-vLLM-NsfwVision.ps1
```

What it should do:
- confirm Docker access
- ensure prerequisite model containers are running
- wait for both endpoints to become healthy
- ensure the Ollama utility model exists
- recreate `agent-zero`
- wait for the UI

## Operational Checks

### UI health

```powershell
curl.exe -sS -I http://127.0.0.1:32772/
```

### Agent Zero logs

```powershell
docker logs --tail 120 agent-zero 2>&1
```

### Chat lane health

```powershell
curl.exe -s http://127.0.0.1:8000/v1/models
```

### Utility/browser lane health

```powershell
curl.exe -s http://127.0.0.1:11434/v1/models
```

## Policy Files Worth Checking First

### Main agent

- `D:\AgentZero\usr\agents\agent0\agent.json`

Use this when:
- Zero starts looping
- Zero ignores direct operator instructions
- Zero misreports installs
- Zero burns context on filler

### Hacker subordinate

- `D:\AgentZero\usr\agents\hacker\agent.json`
- `D:\AgentZero\usr\agents\hacker\prompts\agent.system.main.role.md`
- `D:\AgentZero\usr\agents\hacker\prompts\agent.system.main.tips.md`

Use this when:
- OSINT/security tasks regress
- install logic for recon tools gets sloppy
- FOCA/theHarvester/Amass behavior drifts

## Known Good Tool Classifications

- `SpiderFoot`: Python project with its own venv
- `theHarvester`: upstream project install, not PyPI stub
- `Amass`: official release binary, not `pip install amass`
- `FOCA`: Windows/.NET GUI application
- `exiftool`: distro package on Kali
- `metagoofil`: distro package on Kali

## Update Discipline

After any major change:
1. update `docs/CURRENT_STATE.md`
2. append the event to `docs/BUILD_JOURNAL.md`
3. append a concise operator-facing note to `docs/SESSION_LOG.md`
4. add a milestone if the change materially shifts the operating state
5. commit with a conventional commit message

Recommended commit examples:
- `docs: record split local model architecture`
- `docs: capture foca platform classification`
- `docs: log amass upstream install correction`

## Runbooks

Use the runbooks folder for exact procedures rather than relying on memory:
- `docs/RUNBOOKS/FOCA_WINDOWS.md`
- `docs/RUNBOOKS/THEHARVESTER.md`
- `docs/RUNBOOKS/AMASS.md`
- `docs/RUNBOOKS/GIT_AUTH_SSH.md`
