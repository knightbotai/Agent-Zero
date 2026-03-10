# Milestones

## M1: Local GPU launch automation established

Approximate window:
- January 2026

Result:
- basic Agent Zero launcher and health-check scripts existed locally

Why it mattered:
- moved the environment away from fully manual bring-up

## M2: Persistent local state path normalized

Approximate window:
- early March 2026

Result:
- Agent Zero state standardized around `D:\AgentZero\usr`

Why it mattered:
- stopped losing progress every time the container changed

## M3: Working local vision chat lane recovered

Approximate window:
- March 8-9, 2026

Result:
- local `vLLM` vision chat endpoint became the stable main lane

Why it mattered:
- restored a usable local Agent Zero core

## M4: Launcher upgraded to prerequisite-aware startup

Approximate window:
- March 9, 2026

Result:
- launcher waits for model endpoints and avoids opening a dead UI

Why it mattered:
- reduced false starts and broken launches

## M5: Main agent profile hardened

Approximate window:
- March 9-10, 2026

Result:
- user directives, repeat-loop handling, venv boundaries, and upstream verification rules were persisted into `agent0`

Why it mattered:
- fixed the class of failures that were making the system feel “dumber”

## M6: Separate Heretic utility/browser lane restored

Approximate window:
- March 9-10, 2026

Result:
- utility/browser traffic moved off the vision chat lane

Why it mattered:
- reversed the “one model wearing three hats” architecture collapse

## M7: theHarvester corrected

Approximate window:
- March 10, 2026

Result:
- bogus PyPI stub path removed
- official upstream install path used instead

Why it mattered:
- proved the system could be brought back to upstream-correct installs

## M8: Amass corrected

Approximate window:
- March 10, 2026

Result:
- fake Python package path replaced with official OWASP Amass release binary

Why it mattered:
- removed another repeated install failure class

## M9: FOCA classified correctly

Approximate window:
- March 10, 2026

Result:
- FOCA marked as Windows/.NET-only instead of Linux/Python

Why it mattered:
- prevented more wasted context and wrong-platform setup churn

## M10: Install-method reporting accuracy fixed

Approximate window:
- March 10, 2026

Result:
- Zero now must distinguish between:
  - distro package installs
  - standalone binary installs
  - local Python environment installs

Why it mattered:
- made the system’s own reporting useful again
