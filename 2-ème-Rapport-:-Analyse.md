Durant ces derniers jours, nous avons terminé l'affichage de notre plateau, qui indiquera le nombre de pions avec un chiffre de couleur (pour différiencier les joueurs). Nous avons aussi crée différentes fonctions permettant le fonctionnement du jeu. (ex : fonction d'ajustement des coordonnées entre celles rentrées par l'utilisateur et celles utilisées dans notre tableau + d'autres fonctions)

PS : TOUT est dans le fichier main.c (le reste est ne sert à rien pour l'instant)

# Analyse

Nous allons créer un BACK TRACK qui sera appelée à chaque fois que l'ordinateur devra jouer. Lorsque le joueur jouera, cela sera vérifié par la fonction verif_regles. 

Lorsque c'est à l'IA de jouer, POUR UNE PROFONDEUR=1, le déroulement des étapes est : 

- On prend le 1er pion, on lui ajoute les coordonnées du dé. Celà crée 3 couples de coordonnées. On envoi ces 3 couples dans la fonction verif_règle qui détermine si le déplacement est possible.
- Lorsque c'est possible, on évalue ce coup
- On retient les évaluations
- On fait remonter la meilleure évaluation (BACKTRACK)

## Fonction Evaluation

Nous avons 4 cas possibles (qui peuvent avoir lieu en même temps ou non) : 

* Déplacer un pion dans une case vide 
* Déplacer dans une case qui nous appartient déjà
* Manger un pion adverse 
* Déplacer dans la zone finale ZF (les 6 dernières cases)
* Sortir un pion pour le mettre dans la case "gagné"

L'ordre de priorité serait :

* Niveau 0 : Case vide ET hors ZF
* Niveau 1 : Case nous appartenant ET hors ZF
* Niveau 2 : Case vide ET dans ZF
* Niveau 3 : Case nous appartenant ET dans ZF
* Niveau 4 : Manger ET hors ZF
* Niveau 5 : Manger ET dans ZF
* Niveau 6 : Gagner un pion