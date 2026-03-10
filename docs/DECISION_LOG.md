# Decision Log

## D-001: Prefer practical local architecture over ideal but unsupported model formats

Decision:
- stop chasing a perfect single-model local stack
- prefer a working split architecture

Reason:
- the local runtime and model-format constraints did not support the ideal combination cleanly enough

Status:
- accepted

## D-002: Keep persistent state on `D:\AgentZero\usr`

Decision:
- standardize persisted Agent Zero state on `D:\AgentZero\usr`

Reason:
- container rebuilds were otherwise too destructive
- the user explicitly wanted a local store on a secondary SSD

Status:
- accepted

## D-003: Use `vLLM` for the main vision chat lane

Decision:
- keep the main chat lane on the local `vLLM` vision endpoint

Reason:
- this was the first path that actually stabilized and remained usable under the current constraints

Status:
- accepted

## D-004: Use separate local Heretic text utility/browser lanes

Decision:
- move utility and browser workloads off the chat lane and onto a separate Heretic text model via `Ollama`

Reason:
- one model for chat + utility + browser was degrading planning and tool selection
- a second local `vLLM` lane was not practical with current VRAM usage

Status:
- accepted

## D-005: Treat install method as a first-class decision

Decision:
- classify each tool before installation

Reason:
- multiple failures came from assuming every named tool was a Python package

Status:
- accepted

## D-006: Reserve SpiderFoot’s environment for SpiderFoot only

Decision:
- do not install unrelated standalone tools into SpiderFoot’s venv

Reason:
- environment pollution caused bad installs and poor tool hygiene

Status:
- accepted

## D-007: FOCA is Windows-only for this build

Decision:
- treat FOCA as a Windows/.NET GUI tool

Reason:
- project targets `.NET Framework 4.6.1`
- project type is `WinExe`
- Linux `dotnet run` is the wrong path

Status:
- accepted

## D-008: Distinguish install classes in both reasoning and reporting

Decision:
- require accurate language for:
  - distro package installs
  - standalone binary installs
  - local Python environment installs

Reason:
- inaccurate success reporting hides real state and causes confusion later

Status:
- accepted
