---
tags: [git, merge, revert, rebase, diagnostic]
---

# Opération git en cours — la repérer et l'annuler

Un merge, rebase, revert ou cherry-pick interrompu par des conflits laisse le dépôt dans un **état intermédiaire**. Tant qu'il n'est pas terminé ou annulé, `git status` affiche des chemins `Unmerged`.

## Repérer l'opération

```bash
git status          # "You are currently reverting commit ..." / "rebasing" / "All conflicts fixed but you are still merging"
```

Fichiers témoins dans `.git/` :

| Fichier / dossier | Opération |
|---|---|
| `MERGE_HEAD` | merge |
| `REVERT_HEAD` | revert |
| `CHERRY_PICK_HEAD` | cherry-pick |
| `rebase-merge/`, `rebase-apply/` | rebase |
| `MERGE_MSG` | message préparé (merge, revert, cherry-pick) |

## Codes de conflit (`git status --short`)

| Code | Signification |
|---|---|
| `UU` | both modified |
| `DU` | deleted by us |
| `UD` | deleted by them |
| `AA` | both added |

## Sortir de l'état

```bash
git merge --abort
git revert --abort
git cherry-pick --abort
git rebase --abort
```

- `--abort` remet le dépôt exactement dans l'état d'avant l'opération.
- Alternative brutale : `git reset --hard <ref>` nettoie aussi l'état, mais `--abort` est plus propre (supprime les fichiers témoins).

## Voir aussi

- [[git-revert]]
- [[git-reset-hard-origin]]
- [[git-rebase]]
