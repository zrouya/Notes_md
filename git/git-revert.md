---
tags: [git, revert, merge, historique]
---

# git revert — annuler un commit par un commit inverse

Crée un **nouveau commit** qui applique l'inverse d'un commit existant. L'historique n'est pas réécrit : c'est la façon sûre d'annuler quelque chose de **déjà poussé**.

## Syntaxe / Exemple

```bash
git revert abc123            # annule un commit simple
git revert -m 1 def456       # annule un commit de MERGE (garder le parent 1)
git revert --no-commit a b   # prépare plusieurs inversions, un seul commit

# en cas de conflit
git revert --continue        # après résolution + git add
git revert --skip            # abandonne ce commit, passe au suivant
git revert --abort           # annule toute l'opération, retour à l'état initial
```

## Revert d'un commit de merge

- Un merge a 2 parents : Git doit savoir **par rapport à quel parent** inverser → `-m 1` (ligne principale, en général la branche où l'on était) ou `-m 2`.
- Le message généré indique `reversing changes made to <parent>`.
- ⚠️ Inverser un merge produit souvent **beaucoup de conflits** (`both modified`, `deleted by us/them`).
- ⚠️ Piège : après revert d'un merge, re-merger la même branche **n'apporte plus** ses commits (Git les considère déjà intégrés). Il faut alors « revert le revert ».

## revert vs reset

| | `revert` | `reset --hard` |
|---|---|---|
| Historique | ajoute un commit | déplace le pointeur |
| Déjà poussé ? | ✅ sûr | ❌ nécessite un push force |
| Usage | annuler en public | jeter du local |

## Voir aussi

- [[git-operation-en-cours]]
- [[git-reset-hard-origin]]
- [[git-reflog]]
