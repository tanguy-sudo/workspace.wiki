# Développement et tests

Tout se passe dans `angular/`, sauf les tests e2e qui se lancent depuis la racine du dépôt.

## Commandes

```powershell
cd angular
npm ci                         # installer les dépendances
npm start                      # serveur de développement
npm run build                  # build de production (base href GitHub Pages)
npm test -- --watch=false      # tests unitaires (Vitest)
npm run verify                 # build + tests + vérification TypeScript
```

Le build est produit dans `angular/dist/workspace/app/browser/`.

## Tests e2e (Playwright)

Depuis la racine :

```powershell
python e2e/run.py
```

- Le script construit Angular, sert une copie isolée du site, injecte les fixtures dans le navigateur et déroule les parcours critiques : navigation, persistance, CRUD, import/export, coffre, raccourcis, fenêtres, responsive et verrou d'écriture.
- Le navigateur se choisit avec la variable `WORKSPACE_BROWSER` (Chromium par défaut ; Chrome ou Edge acceptés en local) :

```powershell
$env:WORKSPACE_BROWSER = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
python e2e/run.py
```

- En cas d'échec, captures, HTML et console (sans secrets) sont écrites dans `e2e/artifacts/`.
- La suite n'utilise jamais un profil de navigateur personnel.

> Les tests e2e cherchent les éléments par leur texte visible (par exemple le lien « Projets » du menu). Renommer un libellé demande de mettre `e2e/run.py` à jour.

## Fixtures

Le dossier `fixtures/` contient des données synthétiques :

| Fichier | Usage |
|---|---|
| `workspace-empty.json` | workspace vide |
| `workspace-full.json` | toutes les sections, arbres profonds, récurrences, favoris, corbeille, pièce jointe |
| `workspace-with-vault.json` | coffre actif, deux secrets chiffrés (mot de passe de test : `fixture-master-password`) |
| `workspace-legacy-local-storage.json` | ancienne valeur `localStorage["workspace_data"]` |
| `invalid/workspace-cycle.json` | arbre cyclique, doit être refusé |

Ne jamais importer ces fichiers dans un workspace personnel. Validation :

```powershell
python .github/scripts/validate-fixtures.py
```

## Intégration continue

La CI (`CI/CD`) exécute le build, les tests unitaires, la vérification TypeScript, l'audit des dépendances, la validation des fixtures, les redirections et les tests e2e Chromium. Sur une pull request, seule la validation tourne ; le déploiement n'a lieu qu'après un merge sur `main`.

## Conventions

- Composants Angular standalone, état partagé avec des Signals (aucun store externe).
- Styles globaux dans `angular/src/styles/`, styles de composant à côté du composant.
- Textes de l'interface en français, avec les accents.
