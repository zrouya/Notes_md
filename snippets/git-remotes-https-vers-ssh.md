---
tags: [snippet, git, ssh, powershell, migration]
---

# Migrer en masse les remotes HTTPS vers SSH

Script PowerShell qui parcourt un dossier, trouve chaque dépôt git et réécrit en SSH toutes les remotes HTTPS d'un hôte donné. Le lancer d'abord en `$DryRun = $true`.

## Snippet

```powershell
$GitlabHost = "gitlab.example.com"
$Root       = "$env:USERPROFILE\Sources"
$DryRun     = $true

Get-ChildItem $Root -Recurse -Force -Directory -Filter .git | ForEach-Object {
    $repo = $_.Parent.FullName
    foreach ($remote in (git -C $repo remote)) {
        $url = git -C $repo remote get-url $remote
        if ($url -match "^https://([^@/]+@)?$([regex]::Escape($GitlabHost))/(.+?)(\.git)?/?$") {
            $new = "git@${GitlabHost}:$($Matches[2]).git"
            Write-Host "$repo [$remote]`n   $url`n-> $new"
            if (-not $DryRun) { git -C $repo remote set-url $remote $new }
        }
    }
}
```

## Détails

- Traite **toutes les remotes** (pas seulement `origin`), et les URLs contenant un `user@` (`https://login@hote/...`).
- Port SSH non standard : produire `ssh://git@hote:2222/<chemin>.git`, ou garder la forme courte et mettre `Port` dans [[ssh-config]].
- Pour ne rien modifier dans les dépôts, une alternative existe : `url.<base>.insteadOf` (voir [[git-ssh-vs-https]]).
- Après la migration, supprimer les anciens jetons HTTPS : Gestionnaire d'identifiants Windows, entrées `git:https://<hote>`.

## Voir aussi

- [[gitlab-ssh-mise-en-place]]
- [[git-ssh-vs-https]]
