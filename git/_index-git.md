---
tags: [moc, git]
---

# Git — Map of Content

Notes sur l'usage quotidien de git.

## Branches

- [[git-switch]] — changer de branche (remplace `git checkout` pour ce rôle)
- [[git-switch-create-branch]] — créer une branche locale depuis une branche/réf source
- [[git-push-set-upstream]] — créer la branche distante + suivi (`-u`, `push.autoSetupRemote`)
- [[git-checkout-vs-switch]] — scission de `checkout` en `switch` (branches) + `restore` (fichiers)
- [[git-restore]] — restaurer fichiers & index (rejeter modifs, dé-stager, `--source`)

## Merge

- [[git-fast-forward]] — avancer le pointeur sans commit de merge (`--ff` / `--no-ff` / `--ff-only`)
- [[git-pull-ff-only]] — `pull.ff only` : refuser les merges automatiques quand le local a divergé
- [[git-revert]] — annuler un commit (ou un merge avec `-m`) par un commit inverse
- [[git-operation-en-cours]] — repérer un merge/revert/rebase interrompu (`UU`, `DU`…) et l'annuler (`--abort`)

## Rebase & historique

- [[git-rebase]] — re-baser une série de commits (rejeu, hashes recalculés, règle d'or)
- [[git-rebase-vs-merge]] — historique linéaire vs commit de merge
- [[git-rebase-interactif]] — `rebase -i` : squash/fixup/drop/reword pour nettoyer ses commits
- [[git-pull-rebase]] — récupérer le distant sans commit de merge
- [[git-push-force-with-lease]] — pousser après réécriture d'historique sans écraser autrui
- [[git-reflog]] — filet de sécurité pour revenir à un état précédant un rebase

## Synchronisation avec le distant

- [[git-divergence-local-distant]] — avance/retard, commits propres au local, diff de contenu, `--contains`
- [[git-reset-hard-origin]] — jeter le local et réaligner sur `origin/main`

## Remotes & SSH

- [[git-ssh-fonctionnement]] — ce que git exécute via ssh (`git-upload-pack` / `git-receive-pack`), flux d'un push
- [[gitlab-ssh-mise-en-place]] — procédure GitLab : clé, déclaration, `~/.ssh/config`, test `ssh -T`
- [[git-ssh-vs-https]] — reconnaître le transport d'un remote, en changer (`set-url`, `insteadOf`), diagnostiquer
- [[git-remotes-https-vers-ssh]] — snippet PowerShell : migrer en masse les dépôts clonés en HTTPS
- [[git-ssh-plusieurs-comptes]] — deux comptes sur la même forge avec des alias `~/.ssh/config`
- [[ssh-agent-windows]] — ne plus retaper la passphrase (service Windows + `core.sshCommand`)
- Protocole SSH en détail : [[_index-ssh|Index — SSH]]
