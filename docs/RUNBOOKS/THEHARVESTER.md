# theHarvester Runbook

## Classification

Treat `theHarvester` as:
- an upstream project that must be verified before install

Do not assume:
- `pip install theHarvester` from PyPI is correct

## Failure that already happened

Bad path previously observed:
- `pip install theHarvester`
- result: bogus package `theHarvester 0.0.1`
- symptom: no real CLI / wrong install result

## Correct operating rule

- verify the official upstream repo/docs first
- use the upstream-supported method
- keep the tool in its own folder under `/a0/usr/workdir/theharvester`
- only use a local `.venv` if the upstream method is Python-based

## Minimum verification after install

Before claiming success:
- verify the entry point exists
- run one of:
  - `theHarvester -h`
  - `./.venv/bin/theHarvester -h`
  - equivalent verified entrypoint from the actual install method

## Reporting rule

When documenting the result, say exactly which class of install was used:
- local Python environment install
- distro package install
- standalone binary/release install

Do not simplify the method into “installed successfully” without verification context.
