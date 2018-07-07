La détection de collision sera très simple. Premièrement, on ne doit pas permettre au joueur de monter sur un polygone ayant une normale trop horizontale (sauf si c'est une échelle ou un escalier).

Deuxièmement, le joueur peut bouger d'un polygone à l'autre tant que les deux sont connectés. Chaque "edge" de polygone doit être double-likée. C'est-à-dire qu'on pourra facilement savoir quel polygone est d'un côté et de l'autre ainsi que de savoir le "edge" débute où et finit où. 

Pour créer les structure de données:

* Itérer sur tous les polygones (qui deviennent des nodes)
* Trouves les polygones qui ont au moins un point en commun
* Sur cette liste limitée: Fixer les "edges" ensemble

Pour la détection de collision en tant que tel:

* Si le cercle représentant le joueur ne touche à aucun "edge" du polygone à l'intérieur duquel il se trouve (en testant avec un vecteur de distance orthogonal au "edge"), il n'y a pas de collision
* S'il touche un ou plusieurs "edge(s)" il faut tester le polygone l'autre côté de ce "edge" aussi
* À la fin, on obtient la liste de tous les "edge" solides que le joueur touche en regardant si aucun polygone ne se trouve de l'autre côté du "edge"
* Les "edges" solides poussent le joueur à l'intérieur de l'espace de jeu
* Le mouvement annulé résulte normalement en un joueur qui glisse contre les murs

Pour les escaliers (une marche) et une échelle

* On jette un vecteur de "grab" à partir du cercle dans la direction du mouvement
* On regarde il traverse de où à où et si ça passe pour un mur tagué spécialement comme un échelle
* Si le joueur pousse contre un échelle et regarde en sa direction, sa position Z augmente
* Si le prochain polygone sur lequel le joueur peut marcher est égale ou inférieur à la hauteur d'une marche, il peut donc monter dessus même si la normale de la marche est trop horizontale ou complètement horizontale

Ressources:

* [3d collisions? How old hardware was dealing with them?](https://www.reddit.com/r/gamedev/comments/228bn4/3d_collisions_how_old_hardware_was_dealing_with/)
* [How did really old games handle character-physics interaction with the world?](https://www.reddit.com/r/gamedev/comments/2hjucb/how_did_really_old_games_handle_characterphysics/)