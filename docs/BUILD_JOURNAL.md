# Build Journal

This is the narrative record of the current local Agent Zero build.

Where exact timestamps were not preserved in a machine-readable form, entries are marked as reconstructed from local artifacts, live configuration, and operator session history.

## Phase 0: Foundations and Early Launcher Work

### January 2026

Reconstructed from local script artifacts in `C:\Users\TacIm\Documents\Sol`.

Early work centered on making Agent Zero usable on local GPU hardware with repeatable launch helpers:
- `AgentZero-GPU-README.txt`
- `AgentZero-HealthCheck.ps1`
- `AgentZero-HealthCheck-v2.ps1`
- multiple `Run-AgentZero-*` scripts

This phase established:
- that the environment needed explicit health checks
- that Docker Desktop instability and startup order mattered
- that a stable launcher was worth scripting rather than clicking together manually

## Phase 1: The Local Model Hunt

### Early March 2026

The stack pivoted hard toward a fully local path suitable for the RTX 5090.

Goals during this phase:
- keep Agent Zero local
- keep the model uncensored / Heretic where possible
- support vision if possible
- avoid wasting the 5090
- find something practical rather than idealized

The main search space included:
- `AWQ`
- `NVFP4`
- `vLLM`
- `TensorRT`
- `llama.cpp`
- `Ollama`
- community model variants and abliterated/heretic derivatives

Reality during this phase:
- several model-format combinations that looked attractive on paper did not land cleanly in the local runtime
- vision plus aggressive quantization plus local runtime support was more constrained than expected
- the “perfect” solution did not exist in a ready-made, low-friction form

The practical decision that survived:
- use a working local vision chat lane first
- separate the ideal utility/browser lane problem instead of forcing one model to do everything badly

## Phase 2: The Working Chat Lane

### March 8-9, 2026

The environment stabilized around a local `vLLM` vision setup.

Key outcome:
- `Qwen3-VL-8B`-class vision chat behavior became the practical local chat lane

Supporting work:
- Docker container cleanup
- repeat launcher revision
- persistent state moved to `D:\AgentZero\usr`
- local OpenAI-compatible endpoint wiring

This phase mattered because the project stopped being theoretical. The system had a real local chat path again.

## Phase 3: Agent Zero Regression Triage

### March 9, 2026

Once the chat lane was back, the bigger issue became obvious: Agent Zero behavior quality had regressed.

Observed failures:
- excessive context burn
- repeated payload loops
- weak install-method judgment
- failure to persist user directives
- time/date readback nonsense in responses
- environment pollution between tools
- one-model-for-everything flattening

Representative failure classes:
- installing unrelated tools into SpiderFoot’s venv
- assuming PyPI name matches meant the real tool had been installed
- replying as if rules had been applied without actually changing the configuration
- filling space with “waiting on researcher” or other low-value filler

This phase reframed the problem:
- the core issue was not only the model
- the issue was orchestration, policy, and role collapse

## Phase 4: Profile Hardening and Runtime Split

### March 9-10, 2026

The system was hardened in-place rather than rebuilt from scratch again.

### Main profile fixes

Persisted under `D:\AgentZero\usr\agents\agent0\agent.json`.

Major changes:
- user directives became authoritative
- duplicate payload retries were explicitly banned
- venv rules became tool-aware
- GitHub install research was constrained to sensible sources
- OSINT/security tools required upstream verification first
- FOCA was explicitly classified as a Windows/.NET application
- response filler was explicitly disallowed

### Hacker subordinate overrides

Persisted under `D:\AgentZero\usr\agents\hacker\...`.

Major changes:
- corrected expectations for theHarvester
- corrected expectations for Amass
- corrected expectations for FOCA
- forced more accurate security-tool install behavior

### Model-role split restored

The stack stopped using one local model for all lanes.

Final practical split:
- chat lane: local `vLLM` vision model
- utility lane: local Heretic text model via `Ollama`
- browser lane: same Heretic text model via `Ollama`

This was a decisive improvement because the system stopped asking one smaller model to be:
- vision chat
- utility planner
- browser worker
- subordinate brain

all at once.

## Phase 5: Tool Install Corrections

### SpiderFoot

The system had to be taught that SpiderFoot owns its own environment.

Correction:
- SpiderFoot’s venv became reserved for SpiderFoot only

### theHarvester

What went wrong:
- `pip install theHarvester` landed a bogus `0.0.1` package

Correction:
- remove the stub install
- install the official upstream project in its own proper tool path
- verify the actual CLI before claiming success

### Amass

What went wrong:
- `pip install amass` installed the wrong thing entirely

Correction:
- replace with official OWASP Amass release binary
- verify real executable behavior

### FOCA

What went wrong:
- Zero tried to treat FOCA as a Linux/Python problem
- `dotnet run` on Linux hit `.NET Framework 4.6.1` and `WinExe` reality

Correction:
- classify FOCA as Windows-only
- stop trying to force it through Kali/container runtime paths
- pivot Linux-side metadata work to `exiftool` and `metagoofil`

### exiftool and metagoofil

Result:
- installed as Kali distro packages via `apt`
- then required wording correction so Zero stopped calling them “standalone installs”

## Phase 6: Reporting Accuracy and Tone Fixes

### March 10, 2026

Once the technical behavior improved, a smaller but still important problem remained:
- Zero was describing install methods inaccurately
- Zero was over-reporting normal task completion with hype-y wording

Patch outcome:
- post-install verification required before success claims
- install class must be reported accurately:
  - distro package
  - standalone binary/release
  - local Python environment
- saved memory must preserve exact install method
- task completion replies must stay plain and factual

## Current State of the Build

The build is no longer generically broken.

The project moved from:
- repeated rebuilds
- model-role collapse
- install confusion
- context waste

to:
- stable split architecture
- persistent launcher
- stronger guardrails
- corrected OSINT tool handling
- cleaner operational memory

Remaining weakness:
- delegation is better, but still not always as aggressive or as elegant as desired

That is a narrower and far more fixable problem than where the build was at the start of this recovery cycle.
