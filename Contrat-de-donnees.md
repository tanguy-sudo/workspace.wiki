# Contrat de données

Résumé du document [`DATA-CONTRACT.md`](https://github.com/tanguy-sudo/workspace/blob/main/DATA-CONTRACT.md), qui fait foi. Les types TypeScript sont dans `angular/src/app/core/persistence/workspace-data.ts`.

## Stockage

| Élément | Valeur |
|---|---|
| Base IndexedDB | `workspace` |
| Version du schéma Dexie | `1` |
| Store | `kv` (clé primaire `key`) |
| Racine des données | `{ key: "data", value: WorkspaceData }` |
| Dossier de sauvegarde | `{ key: "backupDirHandle", value: FileSystemDirectoryHandle }` |
| Source historique | `localStorage["workspace_data"]` |

## Racine `WorkspaceData`

| Section | Contenu |
|---|---|
| `projects` | projets avec dossiers et items imbriqués |
| `rh` | arbre de dossiers et documents RH |
| `todos` | tâches (statut, priorité, dates, récurrence, dépendances, pièce jointe) |
| `snippets`, `snippetFolders`, `snippetMixedOrder` | snippets, dossiers, ordre mixte (`f:<id>` / `s:<id>`) |
| `favorites` | arbre de favoris |
| `journal` | entrées de journal |
| `trash` | éléments supprimés (`_trashType`, `_deletedAt`) |
| `recentlyVisited`, `activityLog` | historique de visites et d'activité |
| `settings` | préférences, vues sauvegardées, modèles, configuration du coffre |

Les champs inconnus doivent survivre à une lecture suivie d'une écriture.

## Export JSON complet

```json
{
  "_meta": { "app": "Workspace", "version": 6, "exportedAt": "ISO-8601" },
  "data": { "...": "WorkspaceData" }
}
```

La version d'export (`6`) et la version du schéma Dexie (`1`) sont deux numérotations distinctes. Le JSON complet est sans perte. Markdown, CSV et fichiers individuels du ZIP omettent les identifiants et mots de passe.

## Coffre (format immuable)

PBKDF2-SHA-256 (250 000 itérations, sel de 16 octets), AES-GCM 256 bits, IV de 12 octets, valeurs encodées en Base64 (`iv`, `cipher`). Ne pas ré-encrypter les valeurs existantes sans migration explicite.

## Règles de versionnage

1. Ne pas changer la version Dexie tant qu'il n'y a qu'un store `kv`.
2. Changer la version Dexie uniquement si les stores ou index changent, avec fonction de migration, fixture d'ancienne base et test.
3. Garder la version d'export `6` pour les ajouts optionnels ; l'augmenter seulement si l'enveloppe ou le sens d'un champ change.
4. Tout champ renommé ou supprimé exige une migration versionnée : jamais de suppression silencieuse.
5. Les migrations sont progressives, idempotentes et non destructives.
6. Sauvegarde JSON complète avant un import destructif ou une migration.

## À ne pas faire

Renommer `workspace`, `kv`, `data`, `backupDirHandle` ou `workspace_data` ; découper la racine en plusieurs stores ; écrire des sections isolées au lieu de la racine ; supprimer les champs inconnus ou l'ordre des snippets ; changer la sémantique des récurrences ; stocker un secret en clair.

## Vérification

Un test de contrat relit `fixtures/workspace-full.json` et contrôle toutes les sections, les récurrences, l'ordre mixte des snippets, les pièces jointes, les champs du coffre et un champ inconnu injecté.

```powershell
cd angular
npm test -- --watch=false
```
