Ce rapport portera sur le projet Backgammon réalisé par Axel Pescha et Mélissa L’Hénoret pour le 10/02/2017. Ce compte rendu donnera une explication de notre programme et de nos choix pour réaliser un jeu de backgammon ave intelligence artificielle. Nous donnerons aussi des indications sur les difficultés rencontrées, les ponts forts de notre projet et ce qu’il nous aura apporté.

1. Algorithme
  * Les structures de données
  * Les fonctions annexes à l'IA
  * l'intelligence Artificielle
2. Bilan de l'avancement
3. Les difficultés rencontrées et les points forts du projet
4. Ce que le projet nous a apporté  

# Algorithme
Pour l’affichage nous avons choisi de représenter le joueur en rouge où l’arrivée se situe en haut et l’ordinateur en blanc dont l’arrivée est en bas. De plus, pour le visuel nous avons affiché en deux lignes l’échiquier, une fonction ajustement_coord sert à ajuster les coordonnées rentrées par le joueur, pour qu’elles correspondent au tableau. Les pions gagnés sont affichés dans les cases à droite et les pions mangés en dessous de l’échiquier.
## Structures de données
**Échiquier :**  représenté par un tableau d'int    variable globale
* Négatif: Ordinateur (joueur 0)
* Positif: joueur (joueur 1)<br/>

**Cases d’arrivée et cases de pions mangés :**    variable globale
* 2 int chacune pour chaque joueur<br/>

**Coup :** modélisé par une structure de 4 int
* Int coordonné pion 1	et  int déplacement 1 (1er dé)
* Int coordonné pion 2	et  int déplacement 2 (2ème dé)<br/> 

**Ensemble de coups :** Tableau de coup, Taille 1000<br/>
Elle sera utile pour l’IA afin de conserver toutes les évaluations pour sélectionner le meilleur coup.<br/>

**Variable joueur_actif :**  int booléen en globale
* Joueur 0 / joueur 1<br/>

**Couple de dés :**
* Int dé 1 / int dé 2<br/>

## Fonctions annexe à l’IA
**Fonction trouve_coups_dés :**<br/>
**_Prend en paramètre :_** 	le pointeur sur le tableau de coups possibles<br/> 
**_Renvoie :_**	modifie le tableau « coups possibles » en donnant tous les coups possibles à partir des dés qui sont tirés.<br/><br/> 
La fonction est utilisée par l’IA, afin de donner les coups directement possibles grâce possible. Elle utilisera donc la fonction vérifie_regles, pour valider ces coups. La fonction rechercher_pion est aussi utilisée pour trouver les pions à déplacer. Enfin, Les coups seront rangés dans le tableau coups_possibles.
***
**Fonction trouve_coups :**<br/>
**_Prend en paramètre :_** 	le pointeur sur le tableau de coups possibles<br/>
**_Renvoi :_**	modifie le tableau « coups possibles » en donnant tous les coups possibles<br/> <br/> 
La fonction est utilisée par le joueur et par l’IA à la profondeur 2 et 3 (prof=1, prof=2). Elle fonctionne pareille que la fonction trouve_coups_dés, sauf qu’elle recherche les coups possibles pour toutes les combinaisons de dés possibles.
***