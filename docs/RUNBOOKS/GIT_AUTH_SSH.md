# Git Auth via SSH

## Goal

Stop depending on PAT values pasted into chat for routine pushes to `knightbotai/Agent-Zero`.

## Current state

At the time this file was first written:
- remote URL was still HTTPS
- no SSH keypair existed under `C:\Users\TacIm\.ssh`
- no Git credential helper was configured

Current working state after migration:
- repo remote is now SSH
- active identity file in `C:\Users\TacIm\.ssh\config` is `C:/Users/TacIm/.ssh/github_knightbot_agentzero_user`
- the `_user` suffix exists because the original assistant-created key file ended up with unusable ownership/ACLs for OpenSSH, so a user-owned copy was created and locked down instead

## Safer target state

- generate a dedicated SSH keypair for GitHub use
- add the public key to the GitHub account
- switch repo remotes from HTTPS to SSH

## Local key generation

Recommended command:

```powershell
ssh-keygen -t ed25519 -C "TacIm@Agent-Zero" -f C:\Users\TacIm\.ssh\github_knightbot_agentzero
```

## Public key location

Current active files:
- private key in use: `C:\Users\TacIm\.ssh\github_knightbot_agentzero_user`
- public key registered with GitHub: `C:\Users\TacIm\.ssh\github_knightbot_agentzero.pub`

## Optional SSH config

Example `C:\Users\TacIm\.ssh\config` entry:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile C:/Users/TacIm/.ssh/github_knightbot_agentzero_user
    IdentitiesOnly yes
```

## Remote URL after SSH switch

```powershell
git remote set-url origin git@github.com:knightbotai/Agent-Zero.git
```

## Verification

```powershell
ssh -T git@github.com
git remote -v
git ls-remote origin
git push
```

## Important note

If a PAT was pasted into chat to perform earlier pushes, rotate that token.
