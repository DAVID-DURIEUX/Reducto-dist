# Reducto — Distribution

Ce repo héberge les binaires des releases de **Reducto** — compresseur PDF avec interface graphique sombre.

➡️ **[Télécharger la dernière version](../../releases/latest)**

## À propos

Le code source de Reducto vit dans un repo privé séparé. Ce repo public existe uniquement pour distribuer les binaires sans avoir à embarquer un token GitHub dans l'application.

À chaque tag `v*.*.*` poussé sur le repo principal, un workflow GitHub Actions builde l'exe avec PyInstaller et publie une release ici. L'app installée chez l'utilisateur interroge ce repo (public, donc sans authentification) pour vérifier les mises à jour disponibles, au plus une fois par 24 h.

## Mises à jour

Réducto vérifie automatiquement les mises à jour au démarrage. L'icône **↻** à côté du numéro de version dans la fenêtre principale permet aussi de forcer un check manuel.

## Liens

- [Toutes les releases](../../releases)
