# Rapport sur l’utilisation des outils d’IA
Pour ce projet j'ai choisi d'utiliser l'IA pour des fonctions simple tel que charger un fichier et ecrire dedans car cette partie est assez simple a realiser pour L'IA(si le prompt est bien realisé) et me fais donc gagner du temps. Le fait de n'utiliser l'IA que pour des partie basique et simple a realiser permet d'eviter des heures de débogage a cause de suggestions incomplete ou mal adaptées par l'IA. 

Une autre partie ou j'ai beaucoup utilisé l'IA, est la partie sur les test unitaires. Cette partie étant plus répétitive et sujette a des oublis, chatGPT me permets de:

*  D'identifier les cas de test pertinents : gestion des erreurs, vérification des formats, tri, etc.
* De rédiger des tests de manière modulaire et systématique, tout en respectant les bonnes pratiques de la bibliothèque unittest.

 ---

## experience avec L'IA

### Ce qui a bien fonctionné :
* ChatGPT a permis de couvrir des cas que j'aurais pu négliger, comme la gestion des fichiers inexistants ou mal formattés.
* Les explications données par l'IA étaient claires, ce qui m'a permis de bien comprendre et adapter les suggestions.
* La génération des tests était rapide et directement fonctionnelle.

### pourquoi je n'ai pas utilisé l'IA pour les partie plus complexe du code:
* Le programme est simple et basé sur des concepts fondamentaux bien documentés.
* Ecrire le code moi meme me permet de gagner en experience et de m'ameliorer
* Utiliser l'IA aurait pu générer un code trop générique ou inadapté, nécessitant un temps supplémentaire de débogage.

En résumé, l'IA a été un excellent outil pour optimiser la création des tests unitaires et des parties simple du code, mais je l'ai délibérément écartée pour une bonne partie du développement du code principal afin de rester efficace et éviter les complications inutiles pour un projet de cette ampleur.

---

Exemple de prompt réalisé pour mon code:

Écris une fonction Python nommée load_csv qui charge un fichier CSV situé dans un répertoire donné et qui renvoie un tuple contenant l'en-tête du fichier sous forme de liste et les données sous forme de liste de listes. Voici les contraintes et comportements que la fonction doit respecter :

* La fonction doit accepter trois paramètres : le nom du fichier, le chemin du répertoire et un délimiteur (par défaut une virgule).
* Elle doit vérifier si le fichier existe dans le répertoire et lever une exception FileNotFoundError s'il est introuvable.
* Elle doit vérifier que le fichier n'est pas vide et lever une exception ValueError s'il l'est.
* Elle doit vérifier que le fichier contient exactement 4 colonnes et au moins une ligne d'en-tête et une ligne de données, sinon lever des exceptions ValueError appropriées.
* Lors de la lecture des lignes de données, elle doit convertir les deux premières colonnes en float. Si les types de données sont incorrects, une exception ValueError doit être levée. Si le nombre de colonnes est insuffisant dans une ligne, lever une exception IndexError.
* Ajoute une cinquième colonne 'département', qui sera automatiquement remplie avec le nom du fichier (sans extension).
* Retourne l'en-tête avec la colonne 'département' ajoutée, ainsi que les données formatées.

>comme vous pouvez le constatez, pour obtenir un resultat satisfaisant, il faut etre assez precis et detaillez lorsque l'on effectue le prompt afin d'eviter de devoir trop repasser sur le code.

l'IA a fait une petite erreur que j'ai du corriger dans la creation des test unitaire. 

lors du test data sort, il a mis un nombre en string.
['Item3', '15', 'C'] au lieu de ['Item3', 15, 'C'].
>cette erreur n'étais pas grave car rapide a corriger