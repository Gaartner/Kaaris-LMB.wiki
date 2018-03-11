Welcome to the Kaaris-LMB wiki!
The Maze

Par : ARAUJO Alexandre, KUGBLENU Jean-Ludovic, ADDOU Idriss, LAO Philippe, BENMANSOUR Rayan, FRYDMAN Marc.


_____________________________________________________________________________________________________________
Problème GitHub !!!
ne télécharger que les fichiers en-dessous de git.(de Le Labyrinthe.cbp à zlib1.dll) 
si problème merci de nous contacter sur l’adresses ci-dessous:
jean-ludovic.kugblenu@efrei.net
rayan.benmansour@efrei.net 

______________________________________________________________________________________________________________



Nombres de Joueurs Min/Max : 1 à 26 joueurs   

But du jeu : Un trésor se trouve sur la map, or celle-ci est gardé par un monstre. Ce dernier se déplace aléatoirement dans un rayon de 1 case autour du coffre. Les IA présents sur le terrain doivent retrouver au plus vite le trésor pour pouvoir gagner, tout en évitant le gardien et les monstres / IA présents sur la map  .
Règles du jeu : 
Les IA doivent trouver le coffre dans un temps imparti : 4 min. Donc le déplacement des IA ne se fait pas en tour par tour.
Les IA peuvent ouvrir chaque portes présentes à l’intérieur de la limite de la map défini.
La map se génère aléatoirement et il est possible de la générer autant de fois que possible.
Les IA spawnent aléatoirement sur la map (ou au même endroit pour éviter que certaine IA soient avantagées par rapport à d’autres).
Les atouts que peuvent acquérir les joueurs durant la partie : 
L’ étoile : cet atout permet au joueur qui l’a trouvé sur la map d'anéantir les joueurs ou monstres sur son passage (durée : 20 secondes).
Le bouclier : Permet au joueur l’ayant acquis de se protéger de toutes attaques ennemis. (durée de vie: Une fois que le joueur subit une attaque, elle disparaît)





Amélioration : 
Les IA ont la possibilité de fermer les portes.
instauration d’une jauge permettant de donner des indices sur l’emplacement du coffre (durée  : 10 secondes). 
Atout boussole : Permettant au joueur de savoir s’il se rapproche du coffre grâce à une jauge de distance.


Explication des fonctions :
void jouer : Lance le jeu, elle débloque le tableau pour que les portes puissent s’ouvrir et permettent aux monstres de se déplacer dans la map. 

int PasseSurIcone : Lorsque le curseur de la souris passe sur les portes celle-ci va alors s’illuminer, même principe dans le menu

int CliqueSurIcone : Permet d’ouvrir la porte

int rand_ab : Donne la limite de temps de la partie. Il est importé depuis la SDL

int bouger : Définit le déplacement aléatoire du monstre gardien du coffre.
