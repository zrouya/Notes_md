---
tags: [git, diagnostic, remote, historique]
---

# Diagnostiquer la divergence local / distant

Commandes pour savoir **ce qui diffère** entre une branche locale et sa branche distante, avant de décider de pousser, merger ou tout jeter.

## Syntaxe / Exemple

```bash
git fetch origin

# combien de commits d'avance / de retard (gauche = local, droite = distant)
git rev-list --left-right --count HEAD...origin/main     # ex. "3  0"

# lister les commits présents seulement en local / seulement en distant
git log --oneline origin/main..HEAD
git log --oneline HEAD..origin/main

# vue graphique des deux branches
git log --graph --oneline -15 HEAD origin/main

# quelles branches contiennent un commit donné ?
git branch -a --contains abc123

# le CONTENU diffère-t-il ? (vide = arbres identiques)
git diff --stat origin/main HEAD
```

## Lecture

- `A..B` = commits accessibles depuis B mais pas depuis A.
- `A...B` (3 points) = différence symétrique, utilisée avec `--left-right`.
- Commits « en avance » mais **diff vide** → seulement des commits de merge sans contenu propre : on peut les jeter sans rien perdre.
- Un commit présent uniquement sur `main` local (`--contains` ne liste aucune branche distante) → n'existe nulle part ailleurs.
- Le [[git-reflog]] explique *comment* on en est arrivé là (`pull origin main: Merge made by the 'ort' strategy`).

## Voir aussi

- [[git-reset-hard-origin]]
- [[git-pull-ff-only]]
- [[git-reflog]]
