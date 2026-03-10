# Changelog

## 2026-03-10

- Initialized documentation repository for the local Agent Zero build.
- Added build journal, current-state reference, operations guide, milestone log, decision log, and open issues tracker.
- Recorded the working split-model architecture:
  - local `vLLM` vision chat model
  - separate local `Ollama` Heretic utility/browser model
- Recorded the hardening work already completed in the running environment:
  - repeat-loop guardrails
  - time-readback suppression
  - venv/environment-boundary rules
  - upstream install verification rules
  - FOCA Windows-only classification
  - correct install paths for `theHarvester`, `Amass`, `exiftool`, and `metagoofil`
