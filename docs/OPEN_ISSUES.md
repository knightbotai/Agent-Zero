# Open Issues

## Delegation is improved but not consistently strong

Status:
- open

Observed behavior:
- Zero sometimes still one-man-armies tasks that should cleanly route through a subordinate

Current mitigation:
- delegation rules already exist in the main profile

Next step:
- if behavior regresses again, move from prompt-level shaping to code-level enforcement

## Tool install judgment still needs periodic validation

Status:
- open

Observed behavior:
- major mistakes were fixed, but the system should still be tested periodically on new tools

Current mitigation:
- upstream verification and post-install verification are now explicit rules

Next step:
- validate future installs against these rules and record regressions immediately

## FOCA Windows path is documented but not yet operationalized in this repo

Status:
- open

Observed behavior:
- FOCA is correctly classified as Windows-only, but the actual native-Windows runbook is not yet written here

Next step:
- document the supported Windows prerequisites and run procedure if FOCA remains part of the workflow

## Windows-backed workdir performance overhead

Status:
- open

Observed behavior:
- WSL/Docker warns about file-heavy operations on Windows-mounted paths

Impact:
- performance, not correctness

Next step:
- decide whether to keep convenience-first storage or move high-churn tool repos to Linux-native storage

## Repo automation is not yet in place

Status:
- open

Observed behavior:
- this repo currently depends on disciplined manual updates

Next step:
- optionally add a lightweight session-log script or issue workflow to reduce drift
