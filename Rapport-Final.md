Ce rapport portera sur le projet Backgammon réalisé par Axel Pescha et Mélissa L’Hénoret pour le 10/02/2017. Ce compte rendu donnera une explication de notre programme et de nos choix pour réaliser un jeu de backgammon avec intelligence artificielle. Nous donnerons aussi des indications sur les difficultés rencontrées, les ponts forts de notre projet et ce qu’il nous aura apporté.

1. Algorithme
  * Les structures de données
  * Les fonctions annexes à l'IA
  * l'intelligence Artificielle
2. Bilan de l'avancement
3. Les difficultés rencontrées et les points forts du projet
4. Ce que le projet nous a apporté  

# Algorithme
Pour l’affichage nous avons choisi de représenter le joueur en blanc où l’arrivée se situe en haut et l’ordinateur en rouge dont l’arrivée est en bas. De plus, pour le visuel nous avons affiché en deux lignes l’échiquier, une fonction ajustement_coord sert à ajuster les coordonnées rentrées par le joueur, pour qu’elles correspondent au tableau. Les pions gagnés sont affichés dans les cases à droite et les pions mangés en dessous de l’échiquier.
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
### Fonction trouve_coups_dés :<br/>
**_Prend en paramètre :_** 	le pointeur sur le tableau de coups possibles<br/> 
**_Renvoie :_**	modifie le tableau « coups possibles » en donnant tous les coups possibles à partir des dés qui sont tirés.<br/><br/> 
La fonction est utilisée par l’IA, afin de donner les coups directement possibles grâce possible. Elle utilisera donc la fonction vérifie_regles, pour valider ces coups. La fonction rechercher_pion est aussi utilisée pour trouver les pions à déplacer. Enfin, Les coups seront rangés dans le tableau coups_possibles.
***
### Fonction trouve_coups :
**_Prend en paramètre :_**	le pointeur sur le tableau de coups possibles<br/>
**_Renvoie :_**	modifie le tableau « coups possibles » en donnant tous les coups possibles<br/> <br/> 
La fonction est utilisée par le joueur et par l’IA à la profondeur 2 et 3 (prof=1, prof=2). Elle fonctionne pareille que la fonction trouve_coups_dés, sauf qu’elle recherche les coups possibles pour toutes les combinaisons de dés possibles.
***
### Fonction Evaluation :
**_Prend en paramètre :_** 	aucun<br/>
**_Renvoie :_**	l’évaluation de l’échiquier (float)<br/><br/>
La note est égale à la progression du joueur moins la progression de l’ordinateur. Ainsi elle est égale à zéro à l’initialisation de l’échiquier.<br/><br/>
**La logique :** <br/> 
* Plus le joueur gagne, plus l’évaluation augmente 
* Plus l’ordinateur perd, plus l’évaluation augmente<br/>
Et inversement.<br/>

**Calcul :**<br/>
* Pour chaque joueur 0/1 on donne le rang moyen des pions
* A partir de ce rang moyen on donne un pourcentage de progression
* Le résultat est alors la soustraction du pourcentage du joueur par celui de l’ordinateur<br/>

Pour ces calculs il a fallu prendre en compte le sens de déplacement des joueurs. En effet le jouer se déplace vers le haut et inversement pour l’ordinateur.
***
### Rechercher pion :<br/>
**_Prend en paramètre :_** 	 int rang<br/> 
**_Renvoie :_**	int rang du pion suivant<br/><br/>
La fonction recherche le pion qui appartient au joueur en cours à partir d’une coordonnée.<br/>
* Pour le joueur, la fonction recherche en décroissant cette coordonnée, jusqu’à tomber sur un positif. 
* Pour l’ordinateur, elle recherche en augmentant cette coordonnée, jusqu’à tomber sur un négatif.

***
### Fonction vérifie_règles :<br/>
**_Prend en paramètre :_** 	un coup<br/>
**_Renvoie :_**	booléen  0 pour faux ou 1 pour vrai<br/><br/>
Pour chaque pion  (en fonction du joueur0/1) on teste :<br/>
* Est-ce qu’il dépasse le tableau ?<br/>
* Est-ce qu’il appartient au joueur en cours ?<br/>
* Est-ce que la case est occupée par un seul pion adverse ?<br/>

***
### Fonctions jouer et déjouer:<br/>
**_Prend en paramètre :_** 	un coup<br/>
**_Renvoie :_**	void (modifie l’échiquier)<br/><br/>
Une fonction joue ou déjoue le coup en modifiant l’échiquier. Ces fonctions sont utilisées par l’IA ainsi que dans le gameplay. Ainsi l’IA joue réellement le coup même si le joueur ne le voit pas.

## Intelligence Artificielle
Nous avons eu besoin de trois tableaux de même taille (10 000):<br/>
* 2 tableaux Coups_possibles :<br/>	
    * le 1er définit par la fonction trouve_coups_des qui contient les coups qui peuvent être joués par l’ordinateur en fonction des dés.<br/>
    * Le 2ème définit par la fonction trouve_coups qui contient tous les coups possibles en fonction des combinaisons de dés et du placement des pions soit du joueur, soit de l’ordinateur.
 
* Evaluations :	contiendra les évaluations de l’échiquier, pour chaque coups possibles, à la suite du backtrack.

***
### Fonction ordi_joue:<br/>
**_Prend en paramètre :_** 	aucun<br/>
**_Renvoie :_** 	un coup   (le coup qui sera joué par l’ordinateur)<br/><br/>
On a lancé les dés donc on a 2 valeurs.<br/>
On appelle la fonction trouve_coups_dés. Ces coups seront rangés dans le tableau après vérification.<br/><br/>
Boucle tant qu’on n’a pas fait tous les coups possibles:
* Jouer 
    * On appelle la fonction IA (avec temporaire initialisée à moins l’infini car on cherche à connaitre la première réponse du joueur) qui permettra de remplir les cases du tableau évaluations 
* déjouer<br/>
Après avoir toutes les évaluations pour chaque coup en fonction des dés.<br/>

On prend le minimum du tableau parce que l’ordinateur veut minimiser l’évaluation.<br/>
Enfin, on retourne ce coup.
***
### Fonction IA :<br/>
**_Prend en paramètre :_** 	int profondeur et temporaire<br/>
**_Renvoie :_**	une évaluation de l’échiquier (float)<br/><br/>
A chaque profondeur on change de joueur 0/1.<br/><br/> 
`Si on n’a pas attend la profondeur max=2 :`
* Prof =0 : On recherche les coups possibles du joueur (qui recherche à maximiser l’évaluation) grâce à la fonction trouve_coups.<br/>

* Tant qu’on n’a pas fait tous les coups possibles:
    * jouer
        * On rappelle la fonction IA (récursion), on recherche les coups possibles de l’ordinateur (prof=1)
    * Déjouer<br/>

    Temporaire prend le max entre sa propre valeur et la nouvelle évaluation, si la profondeur est paire, ou le min pour une profondeur impaire. Ainsi à chaque profondeur on prend soit le min soit le max.

`Lorsque Prof==2`
* On évalue l’échiquier.

Fin IA  
# Bilan de l'avancement<br/>
* La fonction trouve_coups_des fonctionne et permet de retrouver des coups pour l'IA à partir des dés qu'elle à reçue.<br/>
Tested & Approuved
* La fonction trouve_coup, en fonction des joueurs, cherche tous les coups possibles pour toutes les combinaisons de dés possibles.<br/> 
Tested & Approuved
* La fonction Evaluer fonctionne. Elle initialise correctement l'évaluation au début de la partie et s'adapte en fonction des déplacements de l'IA, ainsi qu'en fonction des déplacements du joueur.<br/> 
Tested & Approuved
* La fonction déjouer ne fonctionne pas. Cela provoque l'échec du backtrack. En effet, on n'arrive pas à revenir à la configuration de l'échiquier précédant l'appel de la fonction backtrack. Cela fausse tous les compteurs de l'échiquier. Ce problème est survenu lors de l'ajout de la gestion des pions mangés.
* La fonction IA (Le Backtrack) est normalement correcte puisqu'elle fonctionnait avant l'ajout de la gestion des pions mangés.

# Les difficultés rencontrées et les points forts du projet

**Difficultés résolues:**
* Lors de la programmation de l’IA : 
    * la 1ère difficulté a été de se souvenir des coups joués par l’ordinateur avec les dés. Ainsi nous avons pris le parti de faire une fonction pour l’ordinateur qui fera alors appel à l’IA pour trouver les évaluations pour chaque coup.
    * La 2ème difficulté a été de géré la temporaire pour se souvenir de l’évaluation précédente et ainsi faire le min ou le max en fonction de la profondeur. Nous avons donc eu besoin de l’initialiser à moins l’infini et de la passer en paramètre dans l’IA.

**Points Forts:**
La fonction Evaluation:
* Pour faire fonctionne le min/max, il est indispensable que la progression de l'IA, mais aussi celle du joueur soient prisent en compte, pour pouvoir anticiper les coups du joueur. 
* La difficulté réside dans le sens inverse des progressions des différents joueurs. 
* La seconde difficulté fut de modéliser la progression. 
* Nous avons choisi de faire la moyenne des rangs et de mesurer sa progression. 
* la fonction renvoi la progression du joueur moins la progression de l'IA.

# Ce que le projet nous a apporté

L'élaboration de ce projet nous a permit de:
* développer notre capacité à travailler en binôme.
* découvrir ce jeu complexe
* de comprendre grâce à l’implémentation le backtrack et min/max.
* comprendre le principe de l'IA.
* prendre conscience de l'importance de la première phase de réflexion et d'élaboration de la structure de l'algorithme. Cette phase consiste à déterminer les structures de données et le premier algorithme.
* nous mettre en situation de projet collaboratif et autonome.        