# Fonctionnalités

## Tableau de bord

Accès rapides vers chaque section, rappels (aujourd'hui, en retard, épinglés, à venir), aperçu des tâches, « points d'attention » (tâches sans projet, projets sans catégorie, projets dormants…), revue hebdomadaire et éléments récemment visités.

## Recherche globale

Ouverte avec `Ctrl` + `K`. Elle couvre les projets, items, dossiers, fiches RH, tâches et snippets, et ouvre la page cible avec l'élément mis en évidence.

Filtres : `type:`, `tag:`, `priority:`, `status:`, `context:`, `lang:`, `in:`, `folder:`, et recherche exacte entre guillemets (`"boot quotidien"`).

Le journal a sa propre recherche locale : ses entrées ne sont pas indexées par la recherche globale.

## Tâches

- Statuts : à faire, en attente d'info, en cours, terminé.
- Vues : colonnes, liste, priorités ; vues sauvegardées ; modèles de tâches.
- Priorités personnalisables, contexte, tags, rattachement à un projet, champ « Rattaché à ».
- Dépendances entre tâches.
- Récurrence : quotidienne, hebdomadaire (jours choisis), mensuelle (n-ième jour de semaine) et **le premier jour de chaque mois**.
- Temps estimé avec expressions arithmétiques (`60*5`, `(30+15)*2`).
- Rappels avec date et heure.
- **Pièce jointe** ou capture d'écran par tâche (limite de 4 Mio), téléchargeable depuis la tâche.
- Sélection multiple et modification en lot.

## Planification

Génère un plan à partir du temps disponible (formule acceptée, ex. `60+30`), avec filtres de contexte, projet et échéance, et trois modes : équilibré, focus, sprint.

## Projets

- Arborescence de projets et sous-projets, avec catégories.
- Items de type lien, mémo, info, code et mot de passe.
- Bouton **Plein écran** : ouvre l'item comme une page dans un nouvel onglet (titre, copie, retour au projet).
- Le contenu Markdown est rendu (titres, listes, code, tableaux…).
- **Coffre** optionnel (mot de passe maître) : les identifiants et mots de passe sont chiffrés (voir [[Contrat-de-donnees]]).

## RH

Arborescence de dossiers et documents Markdown, avec tags, épinglage, URL et pièces jointes.

## Snippets

Snippets de code avec langage, tags, favoris, dossiers et import de fichiers. Des modèles par défaut sont créés au premier démarrage.

## Journal

Entrées Markdown datées, avec humeur et tags, modèles d'entrée et recherche locale.

## Export, import et sauvegarde

- Export complet en JSON, Markdown ou ZIP ; export par section (CSV pour les tâches, ZIP pour snippets, journal et projets).
- Import de fichiers JSON : par fusion, ou par écrasement uniquement pour une sauvegarde complète Workspace.
- Sauvegarde automatique configurable dans **Paramètres**, vérifiée au chargement de chaque page quand l'intervalle est échu (pas de timer en arrière-plan).
- Dossier de sauvegarde au choix via l'API File System Access quand le navigateur la propose ; sinon téléchargement classique.

## Corbeille

Les suppressions passent par une corbeille (icône dans l'en-tête) : restauration ou suppression définitive.

## Thèmes

12 thèmes et une couleur d'accent personnalisable, via le sélecteur de l'en-tête.
