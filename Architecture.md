# Architecture

## Vue d'ensemble

Application Angular statique hébergée sur GitHub Pages, sans backend. Les données vivent dans IndexedDB. Publication sous `/workspace/app/`, routage par hash.

Les anciennes URL (`todos.html`, `project.html?id=…`) sont de simples redirections générées par `.github/scripts/build-legacy-redirects.py` vers les routes Angular.

## Structure du dépôt

```text
angular/
  src/app/
    core/        persistance, domaine, fichiers, sécurité, export
    features/    dashboard, tâches, projets, RH, journal, snippets, planification, export, paramètres
    shared/      recherche, arbres, rendu Markdown, retours utilisateur, corbeille, favoris
    app.routes.ts
    app.config.ts
  src/styles/    styles globaux
fixtures/        données anonymisées pour les tests
e2e/             parcours navigateur Playwright
.github/
  scripts/       validation de l'artifact, redirections, fixtures, sécurité
  workflows/     CI, déploiement GitHub Pages, rollback
```

## Application

- Les routes associent une URL hash à un composant standalone ; les vues principales sont chargées à la demande.
- Les services portent l'état partagé et les opérations métier avec des Signals.
- Le rendu Markdown passe par un moteur « sûr » (`safe-rendering`) : le HTML produit est contrôlé avant d'être injecté.
- Les fenêtres de dialogue utilisent une directive de piège de focus et sont redimensionnables.

## Persistance

`WorkspaceDbService` adapte IndexedDB via Dexie : base `workspace`, version `1`, store `kv`. La racine complète est stockée dans `kv["data"]` ; le handle du dossier de sauvegarde dans `kv["backupDirHandle"]`. `WorkspaceStoreService` expose cette racine dans l'état Angular en conservant les champs inconnus.

- Les écritures sont regroupées (debounce) et forcées quand l'onglet est masqué ou fermé.
- **Une seule fenêtre peut écrire** : un verrou Web Locks (`workspace:data-write`) réserve l'écriture à une fenêtre par origine ; les autres passent en lecture seule (bandeau « Lecture seule »).
- La valeur historique `localStorage["workspace_data"]` n'est lue que si la base IndexedDB est vide ; elle n'est jamais supprimée.

Détails des formats : [[Contrat-de-donnees]].

## Sécurité

- Aucune donnée n'est envoyée à un serveur.
- Le coffre chiffre identifiants et mots de passe des items (AES-GCM, clé dérivée par PBKDF2).
- Les exports lisibles (Markdown, CSV, fichiers individuels du ZIP) omettent les secrets ; seul le JSON complet les conserve, chiffrés si le coffre est actif.
- Un audit sécurité et accessibilité est disponible dans le dépôt : [`AUDIT-SECURITE-ACCESSIBILITE-ANGULAR.md`](https://github.com/tanguy-sudo/workspace/blob/main/AUDIT-SECURITE-ACCESSIBILITE-ANGULAR.md).

## Documents de référence dans le dépôt

- [`ARCHITECTURE.md`](https://github.com/tanguy-sudo/workspace/blob/main/ARCHITECTURE.md)
- [`DATA-CONTRACT.md`](https://github.com/tanguy-sudo/workspace/blob/main/DATA-CONTRACT.md)
- [`README.md`](https://github.com/tanguy-sudo/workspace/blob/main/README.md)
