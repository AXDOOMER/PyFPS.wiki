Imaginez un vecteur d'un point vers un autre. Ce vecteur a une position de début qui représente l'origine du tir. Ce tire a comme origine un point qui se situe sur un bloc du blockmap. Les polygones contenus dans ce premier bloc doivent toujours être vérifiés. Pour savoir par quels blocs passe le vecteur, un peut tracer une croix en diagonale dans les blocs et regarder pour l'intersection. Une autre méthode est de tracer directement sur les blocs comme dans Wolfenstein 3D. 

Donc, l'algorithme ressemble à ça:
* Créer une liste de polygones
* Ajouter les polygones du bloc d'origine à la liste
* Vérifier les autres blocs pour vérifier si le tir les traverse
* Ajouter le polygones des blocs intersectés dans la liste
* Éliminer les doublons
* Faire des les tests du vecteur sur les polygones pour trouver le point d'impact
* De tous les points d'impact on garde le plus proche
* On vérifie aussi les objets

Ce n'est pas ce qu'il y a de plus efficace. Se baser sur ce qui est fait dans Wolfenstein 3D avec les hitscan et les blocs pourrait l'être plus. [À voir](https://github.com/id-Software/wolf3d/blob/05167784ef009d0d0daefe8d012b027f39dc8541/WOLFSRC/WL_STATE.C#L1021)