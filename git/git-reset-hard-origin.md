---
tags: [git, reset, remote, récupération]
---

# Réaligner une branche locale sur le distant (reset --hard)

Jeter l'état local d'une branche (commits locaux, modifs, opération en cours) pour qu'elle devienne **identique** à sa branche distante.

## Syntaxe / Exemple

```bash
git revert --abort          # (ou merge/rebase --abort) si une opération est en cours
git fetch origin            # met à jour origin/main
git reset --hard origin/main
git clean -fd               # optionnel : supprime les fichiers non suivis
git status                  # "Your branch is up to date with 'origin/main'"
```

## Détails

- `reset --hard` déplace le pointeur de branche **et** écrase index + working tree.
- ⚠️ Modifs non commitées perdues définitivement. Les commits locaux restent récupérables via [[git-reflog]] (~90 j).
- `git clean -fd` : `-f` force, `-d` inclut les dossiers. Ajouter `-n` pour un essai à blanc, `-x` pour inclure les fichiers ignorés (bin/obj…).
- Avant d'agir, vérifier ce qu'on jette → [[git-divergence-local-distant]].

## Sens inverse : ne pas confondre

| Objectif | Commande |
|---|---|
| local ← distant (écraser le local) | `git reset --hard origin/main` |
| distant ← local (écraser le distant) | `git push --force-with-lease` |

Le second réécrit l'historique partagé : à réserver à ses propres branches, voir [[git-push-force-with-lease]].

## Voir aussi

- [[git-operation-en-cours]]
- [[git-divergence-local-distant]]
- [[git-reflog]]
- [[git-restore]]
