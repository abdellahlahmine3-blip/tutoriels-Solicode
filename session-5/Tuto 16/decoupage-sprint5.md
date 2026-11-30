Découpage du Sprint S5
Mission globale
Créer une page PHP modulaire qui charge une liste d’articles stockée dans un tableau et l’affiche proprement dans la page d’accueil.

Plan des sous-tâches
| Étape | Action | Fichier cible | Condition de validation |
|---|---|---|---|
| 1 | Déclarer le tableau des articles | data/articles.php | Le tableau $articles contient 3 articles valides. |
| 2 | Créer une fonction de formatage d'un article | includes/functions.php | La fonction reçoit un article et retourne du HTML. |
| 3 | Inclure les données et afficher les articles avec foreach | index.php | La boucle foreach fonctionne sans erreur. |
| 4 | Tester et vérifier l'affichage | Navigateur Web | Les 3 articles apparaissent avec leur titre et résumé. |

Vérification finale
La dernière sous-tâche est consacrée aux tests dans le navigateur afin de vérifier que les 3 articles s'affichent correctement sans erreur PHP.