[English](mac.md) · **Français**

# Runbook — Mac (MacBook Air, macOS)

Mon poste de travail pour Orchestra : les outils, les réglages Git et SSH, et la pile locale.
Avec cette page, un nouveau Mac est prêt pour Orchestra en une séance. Autres runbooks : [VPS](vps.fr.md) · [debian-lab](debian-lab.fr.md) · [k12-lab](k12-lab.fr.md).

```mermaid
flowchart LR
    M["Mac<br/>Terminal, VS Code, Docker Desktop"] -->|"git push, commits signés"| G["GitHub<br/>victormetral/orchestra"]
    M -->|"ssh debian-lab"| L["debian-lab<br/>machine virtuelle UTM"]
    M -->|"ssh orchestra-vps"| V["VPS<br/>OVHcloud"]
    M -->|"localhost:8080"| D["pile locale<br/>nginx + uptime-kuma"]
```

## Conventions

- **Outils BSD, pas GNU :** les commandes de macOS diffèrent de celles de Linux, par exemple `sed -i ''` au lieu de `sed -i`.
- **Un onglet Terminal et une fenêtre VS Code par projet** (`code -n .`). Lire l'invite (`orchestra (main) ❯`) avant de taper.
- **Dossiers** (règle du 2026-11-17) : `~/Developer` pour les projets perso (`~/Developer/orchestra`), `~/Dev` pour les projets d'école, les documents dans `~/Documents`.
- **Terminal :** profil "Pro", opacité 100 %, sans flou.
- **Un secret ne s'affiche jamais à l'écran :** il est généré directement dans le presse-papiers (`openssl rand -base64 18 | pbcopy`), puis rangé dans l'app Mots de passe.

## 1. Outils en ligne de commande

Prérequis : [Homebrew](https://brew.sh), le gestionnaire de paquets de macOS.

Mac :

```bash
brew install gh jq gitleaks zsh-syntax-highlighting
```

Mac — vérifier :

```bash
brew list --versions gh jq gitleaks zsh-syntax-highlighting
```

Attendu le 2026-12-09 : `gh 2.106.0`, `gitleaks 8.30.1`, `jq 1.8.2`, `zsh-syntax-highlighting 0.8.0`. `brew upgrade` les garde à jour.

Docker Desktop est une app. Mac — la démarrer, puis vérifier :

```bash
open -a Docker
docker version --format '{{.Client.Version}} / {{.Server.Version}}'
```

Attendu : les versions du client et du moteur (`29.5.3 / 29.5.3` le 2026-12-09). Docker Desktop reste ouvert : d'autres projets l'utilisent aussi.

## 2. Un Terminal lisible

Mac — trois lignes à la fin de `~/.zshrc`, après une copie de sauvegarde (coller tout le bloc d'un coup) :

```bash
cp ~/.zshrc ~/.zshrc.bak
cat >> ~/.zshrc <<'EOF'
api() { curl -s "$@" | jq; }
source /opt/homebrew/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
ssh-add --apple-load-keychain -q 2>/dev/null
EOF
source ~/.zshrc
```

- `api <url>` = `curl -s` + `jq` : la réponse d'une API revient colorée et indentée.
- `zsh-syntax-highlighting` : une commande valide passe en vert, une faute de frappe en rouge, avant Entrée.
- `ssh-add --apple-load-keychain` : charge les clés SSH dont la phrase de passe est rangée dans le trousseau de macOS (section 5).

Mac — vérifier :

```bash
grep -nE 'api\(\)|syntax-highlighting|ssh-add' ~/.zshrc
api https://api.github.com/repos/victormetral/orchestra
```

Attendu : les trois lignes, puis une réponse JSON colorée.

## 3. Git : identité et commits signés

Fait le 2026-12-09. Chaque commit et chaque tag est signé avec une clé SSH, et GitHub l'affiche comme "Verified" ([GitHub](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key)).

```mermaid
flowchart LR
    K["~/.ssh/id_ed25519_signing<br/>clé privée, sur le Mac seulement"] -->|"git commit signe"| C["commit signé"]
    C -->|"git push"| G["GitHub<br/>connaît le .pub comme clé de signature"]
    G --> V["Verified"]
```

Mac — identité (`<e-mail>` = mon adresse GitHub, gardée hors de cette page publique) :

```bash
git config --global user.name "Victor Metral"
git config --global user.email "<e-mail>"
git config --global core.editor "code --wait"
```

Mac — une clé qui sert seulement à signer, avec une phrase de passe venant de `openssl rand -base64 18 | pbcopy`, rangée dans l'app Mots de passe et dans le trousseau de macOS :

```bash
ssh-keygen -t ed25519 -C "git signing - MacBook Air" -f ~/.ssh/id_ed25519_signing
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_signing
```

Mac — dire à Git de signer, et quelle clé il peut croire en local :

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519_signing.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
echo "$(git config --global user.email) namespaces=\"git\" $(cat ~/.ssh/id_ed25519_signing.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

Mac — dire à GitHub que c'est une clé de *signature* ([gh ssh-key add](https://cli.github.com/manual/gh_ssh-key_add)) :

```bash
gh auth refresh --hostname github.com --scopes admin:ssh_signing_key
gh ssh-key add ~/.ssh/id_ed25519_signing.pub --type signing --title "git signing - MacBook Air"
```

Mac — vérifier, après un premier commit dans orchestra :

```bash
git config --global --get-regexp '^(gpg|commit|tag)\.|^user\.signingkey'
git log --show-signature -1 --format=%h
gh api repos/victormetral/orchestra/commits/$(git rev-parse HEAD) --jq '.commit.verification | {verified, reason}'
```

Attendu : les six réglages, `Good "git" signature` pour le dernier commit, puis `"verified": true` et `"reason": "valid"` une fois le commit poussé (vérifié sur `fc2e731`, le 2026-12-09).

## 4. gitleaks avant chaque commit

Fait le 2026-12-09. Un seul crochet (un script que Git lance tout seul) pour tous mes dépôts : gitleaks lit les lignes préparées, et un secret bloque le commit.

Mac — le crochet (coller tout le bloc d'un coup ; les commentaires restent en français) :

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

- `--staged` : seulement les lignes ajoutées avec `git add`. `--redact` : un secret trouvé est masqué dans l'affichage, jamais montré.
- `core.hooksPath` : Git cherche les crochets dans ce dossier au lieu du `.git/hooks` de chaque dépôt ([githooks](https://git-scm.com/docs/githooks.html)). Les crochets propres à un dépôt ne tournent alors plus (FinancePilot n'en a pas).

Mac — le fichier de règles (coller tout le bloc d'un coup) :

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

- `useDefault = true` garde toutes les règles fournies par gitleaks ; le fichier en ajoute une : un mot de passe écrit dans une adresse de connexion (`schéma://utilisateur:…@hôte`, avec 6 caractères ou plus à la place de `…`).
- Fausse note trouvée en écrivant cette page : avec un exemple complet dans le commentaire, cette règle elle-même bloquait le commit. L'exemple est raccourci en `…`, sous les 6 caractères qu'elle exige.

Mac — vérifier :

```bash
git config --global core.hooksPath
ls -l ~/.config/git/hooks/pre-commit
```

Attendu : `/Users/<moi>/.config/git/hooks`, et `-rwxr-xr-x` pour le crochet (`x` = exécutable). Chaque `git commit` affiche ensuite `no leaks found`.

## 5. SSH : clés et raccourcis

- `~/.ssh/id_ed25519` (ED25519) : la clé pour debian-lab et le VPS, plus ancienne que ce runbook. Sur un nouveau Mac : `ssh-keygen -t ed25519`, une phrase de passe comme plus haut, puis `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.
- La clé publique arrive sur chaque serveur avec `ssh-copy-id` : [VPS, section 0.1](vps.fr.md#01-envoyer-la-clé-publique).

Mac — les raccourcis, **sur un nouveau Mac seulement** (`>` remplace tout le fichier ; coller tout le bloc d'un coup) :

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

- ssh garde la première valeur trouvée ([ssh_config](https://man.openbsd.org/ssh_config)) : les blocs précis d'abord, `Host *` (toutes les machines) en dernier.
- `SetEnv LC_CTYPE=C.UTF-8` : le Mac peut envoyer `LC_CTYPE=UTF-8`, un nom que Debian ne connaît pas ; `C.UTF-8` existe sur Debian, donc les accents s'affichent sans avertissement `setlocale`.
- `ServerAliveInterval 60` : un petit signal toutes les 60 secondes garde ouverte une connexion inactive.

Mac — vérifier :

```bash
ssh -G orchestra-vps | grep -E '^(hostname|user|identityfile|setenv|serveraliveinterval) '
ssh orchestra-vps hostname
```

Attendu : `hostname 159.173.142.72`, `user debian`, `identityfile ~/.ssh/id_ed25519`, `setenv LC_CTYPE=C.UTF-8`, `serveraliveinterval 60`, puis `vps-7307ed5b`.

## 6. Orchestra en local

La pile tourne sur le Mac depuis le 2026-10-20 : Nginx devant Uptime Kuma, SQLite dans un volume, publiée sur `127.0.0.1` seulement.

Mac :

```bash
git clone https://github.com/victormetral/orchestra.git ~/Developer/orchestra
cd ~/Developer/orchestra
open -a Docker
docker compose up -d
docker compose ps
```

Attendu : deux conteneurs `Up`. Puis <http://localhost:8080> : au premier démarrage, Uptime Kuma demande la base de données (**SQLite**) et un mot de passe d'administrateur (`openssl rand -base64 18 | pbcopy`, rangé dans l'app Mots de passe sous "Uptime Kuma local").

Les ports du Mac :

- `8080` : l'Orchestra local.
- `8081` : le front local de FinancePilot.
- `18080` : le tunnel SSH vers le VPS ([VPS, section 10.4](vps.fr.md#104-ouvrir-uptime-kuma-depuis-le-mac-tunnel-ssh)).

Fin de séance, dans l'onglet d'orchestra seulement : `docker compose down`. Docker Desktop reste ouvert pour les autres projets.
