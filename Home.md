# Workspace

Workspace est une application web personnelle pour organiser son travail : **tâches, projets, RH, snippets de code et journal**, avec recherche globale, rappels et planification.

C'est une application Angular **100 % statique** : pas de serveur, pas de compte. Toutes les données restent dans le navigateur (IndexedDB).

- Application : <https://tanguy-sudo.github.io/workspace/app/#/home>
- Code source : <https://github.com/tanguy-sudo/workspace>

## Sommaire

| Page | Contenu |
|---|---|
| [[Fonctionnalites]] | Ce que fait chaque section de l'application |
| [[Raccourcis-clavier]] | Tous les raccourcis |
| [[Developpement-et-tests]] | Installer, lancer, tester |
| [[Architecture]] | Organisation du code et persistance |
| [[Contrat-de-donnees]] | Formats stockés et exportés, règles de compatibilité |
| [[Deploiement-et-rollback]] | CI/CD, GitHub Pages, retour arrière |

## Démarrage rapide

```powershell
cd angular
npm ci
npm start
```

Puis ouvrir l'URL affichée par Angular CLI.

## À savoir

- Les données sont **propres à un navigateur et à un profil**. Pour les déplacer ou les sauvegarder, utiliser la page **Export** (JSON complet) et l'import de la même page.
- L'application est publiée sous `/workspace/app/` avec un routage par hash (`#/todos`, `#/projects`…).
