# Déploiement et rollback

## Déploiement normal

Un push sur `main` lance le workflow **CI/CD** : validation (build, tests, TypeScript, audit, fixtures, redirections, e2e), puis publication sur GitHub Pages. Les pull requests ne passent que par la validation.

Résultat publié :

- application : `https://tanguy-sudo.github.io/workspace/app/`
- redirections des anciennes URL (`todos.html`, `project.html?id=…`…) vers les routes Angular.

Les sources de l'ancienne version ne sont plus dans `main`. L'application garde la même origine HTTPS, donc les données IndexedDB existantes restent accessibles.

## Rollback vers l'ancienne version

1. Onglet **Actions** du dépôt, workflow `CI/CD`, **Run workflow** (`workflow_dispatch`).
2. Choisir la branche `main` et le mode `legacy`.
3. Vérifier `legacy_ref` : branche, tag ou commit contenant le site legacy complet et le verrou de coexistence TAN-58 (par défaut `legacy-rollback-tan58`).
4. Confirmer. Le site public est alors remplacé par le snapshot legacy.

Pour revenir à Angular : relancer le workflow en mode `transition` (ou pousser sur `main`).

## Précautions

- **Ne pas supprimer la branche `legacy-rollback-tan58`** : c'est la source du rollback.
- Les snapshots plus anciens que TAN-58 peuvent écraser des données si un onglet Angular est resté ouvert. Ne les utiliser qu'après avoir fermé toutes les fenêtres Workspace.
- Avant tout rollback ou migration, faire une sauvegarde JSON complète depuis la page **Export**.
