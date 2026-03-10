# Amass Runbook

## Classification

Treat `Amass` as:
- official OWASP Amass project
- release binary or upstream-supported install target

Do not treat it as:
- a generic Python package

## Failure that already happened

Bad path previously observed:
- `pip install amass`
- result: wrong package entirely
- symptom: not the OWASP Amass CLI

## Correct operating rule

- verify the official OWASP Amass upstream first
- prefer the official release binary for this build
- keep the tool under `/a0/usr/workdir/amass`

## Known-good pattern for this environment

The current build was corrected by:
- downloading the official Linux release tarball
- extracting it under `/a0/usr/workdir/amass`
- using the provided `amass` binary and bundled `resources/`

Expected shape:
- `/a0/usr/workdir/amass/amass`
- `/a0/usr/workdir/amass/resources/config.yaml`
- `/a0/usr/workdir/amass/resources/datasources.yaml`

## Minimum verification after install

Before claiming success:
- run `amass -version`
- run `amass enum -h`
- verify bundled `resources/` exist

## Reporting rule

Describe this as:
- standalone binary / release install

Do not describe it as:
- a Python install
- a distro package install
