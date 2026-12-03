---
tags: [git, reflog, récupération]
---

# git reflog — filet de sécurité après réécriture

Journal de tous les déplacements de `HEAD` (commits, resets, rebases, checkouts). Permet de revenir à un état précédant un rebase « raté ».

## Syntaxe / Exemple

```bash
git reflog
# 7g8h9i HEAD@{2}: rebase: ...
# a1b2c3 HEAD@{3}: commit: mon état avant rebase

git reset --hard HEAD@{3}   # revenir à l'état d'avant
```

## Détails

- Rien n'est perdu immédiatement après un rebase : les anciens commits restent accessibles via le reflog.
- Ils survivent tant que le garbage collector ne les nettoie pas (~90 jours par défaut).
- Indispensable comme garde-fou des opérations qui réécrivent l'historique.

## Lire le reflog pour diagnostiquer

Les entrées expliquent comment une branche est arrivée dans son état :

```
2d333a7 HEAD@{0}: pull origin main: Merge made by the 'ort' strategy.   ← pull qui a créé un merge (divergence)
a635a91 HEAD@{2}: checkout: moving from dev to main
6ae7854 HEAD@{3}: pull origin dev: Fast-forward                         ← pull sans merge
```

Un `Merge made by` sur un pull = la branche locale avait divergé → voir [[git-pull-ff-only]].

## Voir aussi

- [[git-rebase]]
- [[git-rebase-interactif]]
- [[git-reset-hard-origin]]
- [[git-divergence-local-distant]]
