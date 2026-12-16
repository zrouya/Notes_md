---
tags: [git, gitlab, ssh, windows, procedure]
---

# Mettre en place SSH avec un serveur GitLab (Windows)

Procédure de bout en bout : clé, déclaration dans GitLab, config client, test, puis agent pour ne plus retaper la passphrase.

## Étapes

```powershell
# 1. Git doit utiliser le ssh de Windows (sinon l'agent Windows est ignoré)
Get-Command ssh -All | Select-Object Source
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"

# 2. Générer la clé (avec passphrase)
ssh-keygen -t ed25519 -C "poste-xxx"

# 3. Copier la clé publique, puis dans GitLab : avatar > Preferences > SSH Keys > Add new key
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard

# 4. Tester : réponse attendue "Welcome to GitLab, @login!"
ssh -T git@gitlab.example.com
```

`~/.ssh/config` minimal :

```sshconfig
Host gitlab.example.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    AddKeysToAgent yes
    # Port 2222   si l'instance n'écoute pas en SSH sur 22
```

## Détails

- **Date d'expiration** de la clé : parfois imposée par la politique de l'instance, à surveiller.
- **Première connexion** : vérifier l'empreinte du serveur avant de répondre `yes`. GitLab la publie sur `https://<gitlab>/help/instance_configuration`.
- **URL SSH** d'un projet : `git@hote:groupe/sous-groupe/projet.git`. Avec un port non standard : `ssh://git@hote:2222/groupe/projet.git`.
- **Passphrase saisie une seule fois** : voir [[ssh-agent-windows]].
- **Diagnostic** : `ssh -vT git@hote`. Un timeout signifie que le port 22 est filtré. `Permission denied (publickey)` signifie que la clé est absente ou que ce n'est pas la bonne.
- **Migrer les dépôts déjà clonés** en HTTPS : voir [[git-ssh-vs-https]] et [[git-remotes-https-vers-ssh]].

## Voir aussi

- [[ssh-cles-types-generation]]
- [[ssh-config]]
- [[ssh-host-key-known-hosts]]
- [[git-ssh-fonctionnement]]
