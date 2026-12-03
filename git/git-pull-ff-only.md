---
tags: [git, pull, fast-forward, config]
---

# git pull --ff-only — éviter les merges parasites

Fait échouer `git pull` au lieu de créer un commit de merge automatique quand la branche locale a **divergé** du distant.

## Syntaxe / Exemple

```bash
git pull --ff-only

# par défaut, une fois pour toutes :
git config --global pull.ff only
```

## Le problème évité

- `git pull` = `fetch` + `merge`. Si le local a un commit que le distant n'a pas (même ancien, oublié), Git crée silencieusement un commit `Merge branch 'main' of ...`.
- Chaque pull suivant en ajoute un nouveau → la branche locale accumule des merges, devient « ahead » du distant, et le risque est de les **pousser** par erreur.
- Avec `--ff-only` : erreur `fatal: Not possible to fast-forward, aborting.` → signal pour diagnostiquer ([[git-divergence-local-distant]]) puis choisir.

## Que faire quand ça échoue

| Situation | Action |
|---|---|
| Commits locaux à garder | `git pull --rebase` → [[git-pull-rebase]] |
| Commits locaux sans valeur | `git reset --hard origin/main` → [[git-reset-hard-origin]] |

## pull.ff vs pull.rebase

- `pull.ff only` : ne fusionne jamais tout seul, l'utilisateur décide.
- `pull.rebase true` : rejoue automatiquement les commits locaux.
- Si les deux sont définis, `pull.rebase` prend le pas.

## Voir aussi

- [[git-fast-forward]]
- [[git-pull-rebase]]
- [[git-divergence-local-distant]]
