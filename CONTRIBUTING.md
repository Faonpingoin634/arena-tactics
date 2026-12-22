# Règles de travail

## Branches
- `main` : toujours stable, jamais de push direct.
- Une branche par fonctionnalité : `type/SCRUM-numéro-description`
  Exemple : `feat/SCRUM-50-page-connexion`

## Commits (Conventional Commits)
Format : `type(zone): description`
- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `docs` : documentation
- `style` : mise en forme du code
- `refactor` : code réorganisé, même comportement
- `test` : tests
- `chore` : configuration, outils

Exemple : `feat(salon): ajouter le vote pour lancer la partie`

## Pull requests
1. Ouvrir une pull request vers `main` avec le numéro du ticket.
2. Un autre membre relit et approuve.
3. Fusionner, puis supprimer la branche.

## Sécurité
Jamais de mot de passe ni de clé d'API dans le dépôt.
