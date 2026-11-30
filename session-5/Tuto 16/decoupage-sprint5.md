
# Découpage du Sprint S5

## Mission globale

Créer une page PHP modulaire qui charge une liste d’articles stockée dans un tableau et l’affiche proprement dans la page d’accueil.

## Plan de travail

| Étape | Action | Fichier cible | Condition de validation |
|---|---|---|---|
| 1 | Déclarer le tableau des articles | `data/articles.php` | Le tableau `$articles` contient 3 articles valides. |
| 2 | Écrire la fonction de formatage d’un article | `includes/functions.php` | La fonction reçoit un article en paramètre et retourne du HTML propre. |
| 3 | Inclure les données et afficher les articles avec foreach | `index.php` | La boucle foreach parcourt le tableau sans erreur de syntaxe. |
| 4 | Effectuer les tests et vérifier l'affichage | Navigateur Web | Les 3 articles apparaissent avec leur titre et leur résumé, sans erreur PHP. |

## Vérification finale

La dernière étape est consacrée à la recette visuelle et technique.

Les points à vérifier :
- Les 3 articles sont affichés.
- Chaque article possède un titre et un résumé.
- Aucun message d'erreur PHP n'apparaît.
- L'affichage est correct dans le navigateur.