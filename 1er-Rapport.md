Ce qu’on aura besoin :
•	L’échiquier pourra être modélisé comme un tableau en variable globale à deux lignes et 26 colonnes dont on identifiera 4 parties :
	-1ère colonne :
		 avec compteur pions gagnés et compteur pions mangés

	-6 colonnes « Zone Finale » (les 6 cases finales) du Joueur :
		 avec la couleur qui occupe la case et le compteur de pions sur la case

	-12 colonnes cases de déplacements hors zone finale :
		 avec la couleur qui occupe la case et le compteur de pions sur la case

	-6 colonnes « Zone Finale » (les 6 cases finales) de l’Ordi :
		avec la couleur qui occupe la case et le compteur de pions sur la case

	-26e colonne:
		avec compteur pions gagnés et compteur pions mangés

•	Fonction d’affichage échiquier
•	modules : arbres, files, listes
•	fonction tirage de dé
•	fonction de vérification du placement du pion en fonction des règles et de la configuration actuelle de l’échiquier
•	fonction intelligence artificielle (arbre min max)
•	évaluation des coups


Ce qu’il ne faut pas oublier :
•	le jeu change quand tous nos pions sont dans les 6 dernières cases
•	déplacement du deuxième pions après le déplacement du premier
•	choses a vérifier : nb de pions en jeu, dans quelle partie
•	si il y a un pion sorti ou pas
•	double coup si on obtient un double


















 PSEUDO – CODE
Fonction principale :
					
CRÉATION ÉCHIQUIER
INITIALISER ÉCHIQUIER
DÉTERMINATION DU PREMIER JOUEUR
J=0

BOUCLE (tant que personne n’a gagné)
	COUP=2
	TIRAGE DES DES
	SI COUP DOUBLE :
		COUP=4
	FAIRE :	
		AFFICHER ÉCHIQUIER
		ÉVALUATION DE L’ÉCHIQUIER (nb de pions mangés, nb de pions gagnés, nb de pions zone finale)
			SI J=0 (c’est au joueur)
				BON=0
				FAIRE :
					SI PION MANGE=0
						ENTRER COORD DÉPART
					ELSE
						COORD DÉPART = DÉBUT
					ENTRER COORDONNE ARRIVÉE
					IF(VÉRIFIER)
						BON =1
				TANT QUE BON=0
				COUP--
			SI J=1 (c’est a l’ordinateur)
				INTELLIGENCE ARTIFICIELLE (avec évaluation des meilleurs coups)
				COUP=0
		MODIFICATION DE L’ÉCHIQUIER(déplacement des pions dans les cases, modification du tableau)
	TANT QUE :  COUP!=0
	J=1-J


Fonction VÉRIFIER :

Elle prend en paramètre les coordonnées de départ du pion et d’arrivée du pion à déplacer.
Elle retourne les coordonnées d’arrivée du pion.
Ici, il faudra vérifier si les coordonnées entrées par l’utilisateur respectent les règles du jeu en fonction de la configuration actuelle du jeu. (vérifier si cela correspond à un chemin possible dans l’arbre min max)
