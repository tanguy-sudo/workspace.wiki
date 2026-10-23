# Raccourcis clavier

Dans l'application, la touche `?` (ou `,`) ouvre l'aide des raccourcis.

## Général

| Touche | Action |
|---|---|
| `Ctrl` + `K` (ou `Ctrl` + `Espace`) | Recherche globale |
| `?` ou `,` | Afficher / masquer l'aide des raccourcis |
| `n` | Créer un nouvel élément sur la page courante |
| `Échap` | Fermer la fenêtre ou la recherche |

Ces raccourcis sont ignorés pendant la saisie dans un champ de texte.

## La touche `n` selon la page

| Page | Résultat |
|---|---|
| Tableau de bord | Nouveau rappel |
| Tâches | Nouvelle tâche |
| Snippets | Nouveau snippet |
| Projets | Nouveau projet |
| Dans un projet | Nouvel item |
| RH | Nouveau document |
| Journal | Nouvelle entrée |

Sur les autres pages (Export, Planification, Paramètres), `n` ne fait rien. La touche est aussi ignorée quand une fenêtre est déjà ouverte.

Pour ajouter la prise en charge d'une nouvelle page, il suffit de marquer son bouton de création avec l'attribut `data-shortcut-new`.

## Navigation : `g` puis une lettre

Appuyer sur `g`, puis sur la lettre dans la seconde qui suit.

| Séquence | Page |
|---|---|
| `g` `h` | Tableau de bord |
| `g` `t` | Tâches |
| `g` `s` | Snippets |
| `g` `j` | Journal |
| `g` `p` | Projets |
| `g` `r` | RH |
| `g` `e` | Export |
| `g` `n` | Planification |

## Éditeur Markdown

`Ctrl` + `K` insère un lien quand le curseur est dans l'éditeur Markdown (au lieu d'ouvrir la recherche globale).
