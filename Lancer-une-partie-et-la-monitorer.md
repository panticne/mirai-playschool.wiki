# Lancer une partie et la monitorer
Vous retrouverez sur cette page des explications vous permettant de lancer une partie.

## Pré-requis 
- Avoir installé une ou plusieurs Raspberry Pi Zero W
- Machine virtuelle Debian 8.11 Jessie [(osboxes)](https://github.com/panticne/mirai-playschool/wiki)
- Python3, pip3 installé
- Fichier server.py

## Mise en place
Installez à l'aide de pip3 la librairie art
```
pip3 install art
```
Lancez ensuite le serveur à l'aide de la commande
```
python3 server.py --timer <durée en minutes> --delay <durée en secondes>
```
Vous allez ainsi créer une partie durant _timer_ minutes et vous recevrez le score des joueurs toutes les _delay_ secondes.

Branchez ensuite toutes les cartes avec lesquelles vous souhaitez jouer. Ces dernières s'annonceront automatiquement auprès du serveur.

Une fois que le réseau est mis en place vous pourrez demander aux élèves de se connecter sur le réseau et de lancer le script client-annonce-joueur.py

Les actions que vous pouvez effectuer sont accessibles en saisissant la commande 9 sur le prompt principal.

En résumé ici :
- _1_ permet d'accéder au prompt de configuration et lancement de partie.
   - _1_ permet de set la durée d'une partie.
   - _2_ permet de set le temps de synchronisation des scores.
   - _3_ permet de lancer une partie.
   - _4_ permet de définir le nombre minimal de joueurs.
   - _5_ permet de définir le nombre minimal de cartes.
   - _6_ permet de retourner au menu principale.
- _select < id >_ permet d'obtenir le shell de la machine possédant l'ID _id_.
- _3_ permet de lister toutes les cartes connectées ainsi que leur ID.
- _4_ permet de lister tous les joueurs présents.
- _5_ permet de déconnecter tous les joueurs et toutes les cartes du jeu. 
- _6_ permet de redémarrer toutes les cartes du réseau.
- _7_ permet d'afficher l'historique des parties précédentes crées dans le fichier "historique.txt".
- _8_ permet d'afficher le contenu du fichier "historique.txt".
- _9_ permet d'afficher l'aide .

Pour quitter l'application, tapez la commande <ctrl+c>

Une fois que tous les joueurs et toutes les cartes sont connectées, lancez une partie.

Il est conseillé de redémarrer les cartes entre chaque partie rejouée afin que le contenu de /home/pi soit nettoyé.

Vous pouvez affichez le prompt au rétroprojecteur dans le cas où cet environnement est utilisé dans une salle équipée pour, ainsi les élèves pourront voir leur score.

Voici une liste des commandes que vous pouvez effectuer avec le reverse shell 
```
cd, ps , ls , pwd, cat , mv, mkdir, rmdir, rm , touch, cd, chmod, chown, chgrp, kill
wget (Cette commande fonctionne mais crée des problèmes d’affichage, il faudrait consommer deux fois l’output de wget, une fois pendant le téléchargement et une fois après car un décalage est créé).
```