Code pastebin infini: https://paste.debian.net/1031752/

Code compilable en ligne: http://cpp.sh/9ab5w

BUG: Si on met un polygone qui est juste constitué d'un point ou de deux points pour faire une ligne, il est pas ajouté. Je pense que ça aurait rapport au fait que les points sont alignés sur un axe et n'ont pas d'aire. Pour corriger ça, il faut ajouter des `=` dans les comparaisons de la méthode `touch` qui fait les tests entre les polygones et les blocs. C'est pas la meilleure solution à cause de la duplication.

![2018-07-02-144856](https://user-images.githubusercontent.com/6194072/42190194-c1a09c38-7e29-11e8-8fee-28e5c977fc47.jpg)

