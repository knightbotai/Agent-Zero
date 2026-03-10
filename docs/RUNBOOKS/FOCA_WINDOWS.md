# FOCA on Windows

## Classification

FOCA is treated as:
- Windows-native
- C# / .NET Framework application
- GUI application

It is not treated as:
- a Python project
- a Linux-native `dotnet run` target
- a tool that belongs in a Kali/container Python venv

## Why

The local investigation showed:
- target framework: `.NET Framework 4.6.1`
- project type: `WinExe`

That makes Linux container execution via `dotnet run` the wrong path for this build.

## Rules

- Do not create a Python `.venv` for FOCA.
- Do not try to run FOCA in the Kali/container environment with `dotnet run`.
- Record FOCA as Windows-only unless a deliberately tested Wine workflow is documented.

## Linux-side substitute tools

For metadata extraction inside the Kali/container environment, current substitutes are:
- `exiftool`
- `metagoofil`

## Future work

If FOCA remains in scope, document:
- required Windows prerequisites
- recommended install source
- whether SQL Server requirements must be satisfied in the target workflow
- how results should be exported back into the broader OSINT process
