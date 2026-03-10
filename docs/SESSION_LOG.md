# Session Log

Append-only operating notes for major live sessions.

## 2026-03-10 - Documentation repository initialized

Summary:
- Created the dedicated `Agent-Zero` GitHub documentation repo and published the first pass of the operating record.

What was added:
- repository README and changelog
- current-state record
- build journal
- milestone log
- decision log
- operations guide
- open issues tracker
- issue and PR templates

Why it mattered:
- the project stopped depending on chat memory alone
- major architecture and recovery decisions now have a durable home

Repo state:
- local path: `C:\Users\TacIm\Documents\GitHub\Agent-Zero`
- remote: `https://github.com/knightbotai/Agent-Zero.git`
- initial commit: `c0ed442`

## 2026-03-10 - Reporting and install-method policy tightened

Summary:
- Updated live Agent Zero guardrails so install results must be verified and described accurately.

What changed:
- success claims now require post-install verification
- distro package installs must be described as distro/system package installs
- standalone binary installs must be described as standalone/release installs
- local Python installs must be described as local Python environment installs
- celebratory task-complete wording was explicitly discouraged

Why it mattered:
- the system had started to report normal `apt` installs as if they were isolated standalone tool installs
- that language drift made the operating record less trustworthy

## 2026-03-10 - Runbooks and safer Git auth plan added

Summary:
- Added the first runbooks and prepared the shift away from PAT-in-chat Git pushes.

What changed:
- added explicit runbooks for FOCA, theHarvester, and Amass
- added an SSH Git auth runbook
- planned the move to SSH-based repo auth

Why it mattered:
- future iterations need exact procedures
- Git auth should not depend on pasting tokens into chat

## 2026-03-10 - SSH remote verified for the Agent-Zero repo

Summary:
- Switched the `Agent-Zero` repo remote from HTTPS to SSH and verified repo access over SSH.

What changed:
- `origin` now points to `git@github.com:knightbotai/Agent-Zero.git`
- GitHub host key was added to `known_hosts`
- a user-owned private key copy was used because the original assistant-created key file had unusable ownership/ACLs
- `git ls-remote origin` succeeded over SSH

Why it mattered:
- future updates to the repo no longer need PAT-based pushes
- the repo auth path is now durable and safer than pasting credentials into chat
