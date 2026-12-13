**English** · [Français](mac.fr.md)

# Runbook — Mac (MacBook Air, macOS)

My workstation for Orchestra: the tools, the Git and SSH settings, and the local stack.
With this page, a new Mac is ready to work on Orchestra in one session. Other runbooks: [VPS](vps.md) · [debian-lab](debian-lab.md) · [k12-lab](k12-lab.md).

```mermaid
flowchart LR
    M["Mac<br/>Terminal, VS Code, Docker Desktop"] -->|"git push, signed commits"| G["GitHub<br/>victormetral/orchestra"]
    M -->|"ssh debian-lab"| L["debian-lab<br/>UTM virtual machine"]
    M -->|"ssh orchestra-vps"| V["VPS<br/>OVHcloud"]
    M -->|"localhost:8080"| D["local stack<br/>nginx + uptime-kuma"]
```

## Conventions

- **BSD tools, not GNU:** macOS commands differ from Linux ones, for example `sed -i ''` instead of `sed -i`.
- **One Terminal tab and one VS Code window per project** (`code -n .`). Read the prompt (`orchestra (main) ❯`) before typing.
- **Folders** (rule of 2026-11-17): `~/Developer` for personal projects (`~/Developer/orchestra`), `~/Dev` for school projects, documents in `~/Documents`.
- **Terminal:** "Pro" profile, opacity 100 %, no blur.
- **Secrets never appear on screen:** generated straight into the clipboard (`openssl rand -base64 18 | pbcopy`), then stored in the Passwords app.

## 1. Command-line tools

Prerequisite: [Homebrew](https://brew.sh), the package manager for macOS.

Mac:

```bash
brew install gh jq gitleaks zsh-syntax-highlighting
```

Mac — check:

```bash
brew list --versions gh jq gitleaks zsh-syntax-highlighting
```

Expected on 2026-12-09: `gh 2.106.0`, `gitleaks 8.30.1`, `jq 1.8.2`, `zsh-syntax-highlighting 0.8.0`. `brew upgrade` keeps them up to date.

Docker Desktop is an app. Mac — start it, then check:

```bash
open -a Docker
docker version --format '{{.Client.Version}} / {{.Server.Version}}'
```

Expected: the client and engine versions (`29.5.3 / 29.5.3` on 2026-12-09). Docker Desktop stays open: other projects use it too.

## 2. A readable Terminal

Mac — three lines at the end of `~/.zshrc`, after a backup (paste the whole block at once):

```bash
cp ~/.zshrc ~/.zshrc.bak
cat >> ~/.zshrc <<'EOF'
api() { curl -s "$@" | jq; }
source /opt/homebrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
ssh-add --apple-load-keychain -q 2>/dev/null
EOF
source ~/.zshrc
```

- `api <url>` = `curl -s` + `jq`: an API answer comes back coloured and indented.
- `zsh-syntax-highlighting`: a valid command turns green, a typo turns red, before Enter.
- `ssh-add --apple-load-keychain`: loads the SSH keys whose passphrase is stored in the macOS keychain (section 5).

Mac — check:

```bash
grep -nE 'api\(\)|syntax-highlighting|ssh-add' ~/.zshrc
api https://api.github.com/repos/victormetral/orchestra
```

Expected: the three lines, then a coloured JSON answer.

## 3. Git: identity and signed commits

Done on 2026-12-09. Every commit and every tag is signed with an SSH key, and GitHub shows it as "Verified" ([GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key)).

```mermaid
flowchart LR
    K["~/.ssh/id_ed25519_signing<br/>private key, Mac only"] -->|"git commit signs"| C["signed commit"]
    C -->|"git push"| G["GitHub<br/>knows the .pub as a signing key"]
    G --> V["Verified"]
```

Mac — identity (`<e-mail>` = my GitHub address, kept out of this public page):

```bash
git config --global user.name "Victor Metral"
git config --global user.email "<e-mail>"
git config --global core.editor "code --wait"
```

Mac — a key used only for signing, with a passphrase from `openssl rand -base64 18 | pbcopy`, stored in the Passwords app and in the macOS keychain:

```bash
ssh-keygen -t ed25519 -C "git signing - MacBook Air" -f ~/.ssh/id_ed25519_signing
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_signing
```

Mac — tell Git to sign, and which key it may trust locally:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519_signing.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
echo "$(git config --global user.email) namespaces=\"git\" $(cat ~/.ssh/id_ed25519_signing.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Mac — tell GitHub the key is a *signing* key ([gh ssh-key add](https://cli.github.com/manual/gh_ssh-key_add)):

```bash
gh auth refresh --hostname github.com --scopes admin:ssh_signing_key
gh ssh-key add ~/.ssh/id_ed25519_signing.pub --type signing --title "git signing - MacBook Air"
```

Mac — check, after a first commit in orchestra:

```bash
git config --global --get-regexp '^(gpg|commit|tag)\.|^user\.signingkey'
git log --show-signature -1 --format=%h
gh api repos/victormetral/orchestra/commits/$(git rev-parse HEAD) --jq '.commit.verification | {verified, reason}'
```

Expected: the six settings, `Good "git" signature` for the last commit, then `"verified": true` and `"reason": "valid"` once the commit is pushed (checked on `fc2e731`, 2026-12-09).

## 4. gitleaks before every commit

Done on 2026-12-09. One hook (a script Git runs by itself) for all my repositories: gitleaks reads the staged lines, and a secret blocks the commit.

Mac — the hook (paste the whole block at once; the comments stay in French):

```bash
mkdir -p ~/.config/git/hooks
cat > ~/.config/git/hooks/pre-commit <<'EOF'
#!/bin/sh
# ==========================================================
#  pre-commit : lancé par Git avant chaque commit, dans tous mes dépôts
#  gitleaks lit les lignes ajoutées (git add) ; un secret → commit refusé
# ==========================================================

exec gitleaks git --pre-commit --staged --redact --verbose --no-banner --config "$HOME/.config/gitleaks/gitleaks.toml"
EOF
chmod +x ~/.config/git/hooks/pre-commit
git config --global core.hooksPath ~/.config/git/hooks
```

- `--staged`: only the lines added with `git add`. `--redact`: a secret found is masked in the output, never shown.
- `core.hooksPath`: Git looks for hooks in this folder instead of each repository's `.git/hooks` ([githooks](https://git-scm.com/docs/githooks.html)). A repository's own hooks then stop running (FinancePilot has none).

Mac — the rules file (paste the whole block at once):

```bash
mkdir -p ~/.config/gitleaks
cat > ~/.config/gitleaks/gitleaks.toml <<'EOF'
# ==========================================================
#  gitleaks.toml : les règles de gitleaks (global, tous mes dépôts)
#  Les règles par défaut + une règle pour les mots de passe dans les adresses
# ==========================================================

# Garder toutes les règles fournies par gitleaks
[extend]
useDefault = true

# Ajouter : un mot de passe écrit dans une adresse (postgresql://user:…@hôte)
[[rules]]
id = "password-in-url"
description = "Mot de passe dans une adresse de connexion"
regex = '''[a-zA-Z][a-zA-Z0-9+.-]*://[^:@/\s]+:([^@/\s]{6,})@'''
secretGroup = 1
EOF
```

- `useDefault = true` keeps every rule shipped with gitleaks; the file adds one rule: a password written inside a connection address (`scheme://user:…@host`, with 6 characters or more in place of `…`).
- Wrong note found while writing this page: with a full example in the comment, this very rule blocked the commit. The example is shortened to `…`, under the 6 characters the rule asks for.

Mac — check:

```bash
git config --global core.hooksPath
ls -l ~/.config/git/hooks/pre-commit
```

Expected: `/Users/<me>/.config/git/hooks`, and `-rwxr-xr-x` for the hook (`x` = executable). Each `git commit` then prints `no leaks found`.

## 5. SSH: keys and shortcuts

- `~/.ssh/id_ed25519` (ED25519): the key for debian-lab and the VPS, older than this runbook. On a new Mac: `ssh-keygen -t ed25519`, a passphrase as above, then `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.
- The public key reaches each server with `ssh-copy-id`: [VPS, section 0.1](vps.md#01-send-the-public-key).

Mac — the shortcuts, **on a new Mac only** (`>` replaces the whole file; paste the whole block at once):

```bash
cat > ~/.ssh/config <<'EOF'
Host debian-lab
HostName 192.168.64.3
User victor
IdentityFile ~/.ssh/id_ed25519
IdentitiesOnly yes
SetEnv LC_CTYPE=C.UTF-8

Host orchestra-vps
HostName 159.173.142.72
User debian
IdentityFile ~/.ssh/id_ed25519
IdentitiesOnly yes
SetEnv LC_CTYPE=C.UTF-8

Host *
ServerAliveInterval 60
EOF
chmod 600 ~/.ssh/config
```

- ssh keeps the first value it finds ([ssh_config](https://man.openbsd.org/ssh_config)): the precise blocks come first, `Host *` (every machine) last.
- `SetEnv LC_CTYPE=C.UTF-8`: the Mac can send `LC_CTYPE=UTF-8`, a name Debian does not know; `C.UTF-8` exists on Debian, so accents display without `setlocale` warnings.
- `ServerAliveInterval 60`: a small signal every 60 seconds keeps an idle connection open.

Mac — check:

```bash
ssh -G orchestra-vps | grep -E '^(hostname|user|identityfile|setenv|serveraliveinterval) '
ssh orchestra-vps hostname
```

Expected: `hostname 159.173.142.72`, `user debian`, `identityfile ~/.ssh/id_ed25519`, `setenv LC_CTYPE=C.UTF-8`, `serveraliveinterval 60`, then `vps-7307ed5b`.

## 6. Orchestra locally

The stack has run on the Mac since 2026-10-20: Nginx in front of Uptime Kuma, SQLite in a volume, published on `127.0.0.1` only.

Mac:

```bash
git clone https://github.com/victormetral/orchestra.git ~/Developer/orchestra
cd ~/Developer/orchestra
open -a Docker
docker compose up -d
docker compose ps
```

Expected: two containers `Up`. Then <http://localhost:8080>: on the first start, Uptime Kuma asks for the database (**SQLite**) and an administrator password (`openssl rand -base64 18 | pbcopy`, stored in the Passwords app as "Uptime Kuma local").

Ports on the Mac:

- `8080`: the local Orchestra.
- `8081`: the local FinancePilot front.
- `18080`: the SSH tunnel to the VPS ([VPS, section 10.4](vps.md#104-reach-uptime-kuma-from-the-mac-ssh-tunnel)).

End of a session, in the orchestra tab only: `docker compose down`. Docker Desktop stays open for the other projects.
