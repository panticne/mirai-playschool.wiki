# Architecture du jeu

Ce document explique brièvement l'implémentation et le fonctionnement des différents modules du jeu. Tous les codes produits sont documentés en docstring et il est vivement recommandé de lire le rapport fait lors de ce projet ainsi que les commentaires permettant de comprendre le code mis en place.

## server.py

Ce fichier est le serveur central du jeu. Il permet de connecter des joueurs et des cartes à une partie.

La connexion des cartes se fait automatiquement à l'aide du script _auto-join-python.py_.

Lorsque le serveur est lancé et qu'il reçoit une connexion d'un joueur ou d'une carte, le serveur va stocker la connexion dans une liste et notifier le maître du jeu qu'une connexion a eu lieu et va préciser si il s'agit d'un joueur ou d'une carte et va dans tous les cas afficher l'adresse IP.

Les actions que l'on peut effectuer dans le prompt sont décrites dans ce [wiki](https://github.com/panticne/mirai-playschool/wiki/Lancer-une-partie-et-la-monitorer).

Le serveur peut se connecter à l'aide d'un reverse shell aux cartes et y effectuer des commandes en tant que root. La liste des commandes vérifiées est également présente dans le wiki cité précédemment.

Un fichier historique.txt doit être crée avant de lancer une partie afin que le server puisse y inscrire les résultats de chaque partie. Il est également possible pour le server de fermer toutes les connexions établies et de reboot toutes les cartes afin de lancer les cron décrit dans le [wiki](https://github.com/panticne/mirai-playschool/wiki/Mise-en-place-de-l'environnement). Entre autre nous effaçons le contenu du /home/pi afin d'éviter de garder des fichiers installés de partie précédentes.

La configuration de la partie se fait sur le server et permet de définir un timer, un temps de synchronisation, un nombre minimal de joueurs et un nombre minimal de cartes.

Des requêtes sont périodiquement envoyées aux attaquants et aux cartes afin de vérifier que ces derniers sont toujours connectés. Si une déconnexion a lieu, un message s'affiche donnant des informations sur la connexion perdue (ip et type).

Le serveur envoie plusieurs types de requêtes qui sont parsées par les clients et les joueurs afin d'effectuer l'action demandée.

[shutdown] -> Déconnecte le joueur ou le client de la partie.
[reboot] -> Redémarre la carte obtenant cette commande.
[go,score,delay] -> Lance le monitoring sur les cartes pour une partie contenant les joueurs présents dans score et le score sera envoyé toutes les delay secondes.
[stop] -> Indique la fin de la partie aux cartes
[infected,player] -> Indique à toutes les cartes que player a effectué une infection et qu'il faut mettre à jour ces informations.
[reverse,cmd] indique qu'une commande pour le reverse shell veut être effectuée.

Il est impossible de lancer une partie sans joueur ou sans carte.

Le score est recalculé toutes les _delay_ secondes. Ce qui implique que si une carte se déconnecte pendant une partie, tous les joueurs ayant obtenu des points sur cette dernière sont perdus.

L'instanciation se fait à l'aide de thread. Les méthodes create_workers() et create_jobs() sont utilisées afin de créer les threads effectuant les actions décrites dans ces méthodes.

Un thread est utilisé pour écouter les clients, un autre pour les joueurs, un autre permet de gérer le prompt et deux autres threads surveillent l'état de connexion des joueurs et des cartes.

Pour ajouter des fonctionnalités à effectuer en parallèles des tâches de base, il vous suffit de créer une méthode. L'ajouter dans work. Ajouter un thread dans NUMBER_OF_THREADS et le numéro de l'action dans JOB_NUMBER.

Des variables de contrôle sont mise en place afin de gérer l'exécution d'un timer et de l'écoute du score. Si toutes les cartes se sont déconnectées lors d'une partie, la partie s'arrête et le serveur se met en attente de joueurs et de cartes.

## client.py

Ce fichier permet de monitorer le scan, login et l'infection d'une carte et permet d'obtenir un reverse shell sur le composant, même si un élève prend possession de la carte. Il nécessite la présence de player.py afin de fonctionner.

Le scan est monitoré à l'aide de la commande
```
tcpdump -l dst <ip_card>
```

Nous capturons ainsi tout le trafic à destination de la carte. Nous vérifions ensuite si la source est un joueur de la partie. Si c'est le cas un point est attribué au joueur.

Le login est monitoré à l'aide de la commande
```
who
```
Cette commande est exécutée périodiquement et nous regardons si l'adresse IP d'un joueur apparaît. Si c'est le cas, le joueur en question obtient un point

L'infection est monitoré à l'aide de la commande
```
lsof -i -P -n
```

Cette commande va vérifier la liste des fichiers ouverts. Nous allons vérifier qu'un fichier ouvert avec python3 est présent et qu'une connexion a lieu entre l'adresse IP du joueur et la carte actuelle. Ce qui signifie que le joueur a réussi à connecter la carte à son CNC. Deux points lui seront attribués.

Lorsque la carte est infectée, nous envoyons au joueur la requête "infected". Ce dernier se chargera d'avertir tout le jeu qu'une carte a été infectée et qu'il faut attribuer des points au joueur l'ayant infecté lorsque sa carte effectue une action.

A noter également que seul le premier joueur a avoir infecté une carte obtiendra le droit d'obtenir des points grâce à cette carte lorsqu'elle effectuera des actions comme le scan ou un login.



Le script _auto-join-python.py_ permet de chercher à reconnecter en permanence la carte au serveur une fois que celui-ci est lancé. Nous gardons ainsi en permanence la main sur la carte. Le script étant lancé avec le compte root, il est impossible pour un élève connecté sur une carte d'arrêter le monitoring. Même dans le cas où un élève a la capacité de fermer telnet ou SSH, il lui sera impossible d'arrêter l'application. Nous gardons donc ainsi la main sur la carte et l'utilisation du reverse shell permet d'effectuer des actions sur la carte, comme par exemple installer un nouveau fichier de monitoring, kill des processus, redémarrer la carte, l'éteindre, etc.

Au lancement du client 5 threads sont crées (et de nouveaux peuvent être ajoutés en imitant le modèle existant) à l'aide de create_workers et create_jobs. 

Un thread sert à se connecter au serveur et à écouter les requêtes, 3 threads servent à monitorer les défis et le dernier sert à envoyer périodiquement le score.

Les threads se mettent en attente du signal de début de partie afin de pouvoir s'exécuter.

Le client permet de traiter ces requêtes du serveur

[shutdown] -> Déconnecte la carte du jeu
[reboot] -> Lance la commande sudo reboot
[go,score,delay] -> Lance le monitoring sur les cartes en mettant la variable de contrôle à True, instancie le tableau des scores et delay est utilisé dans send_score_server()
[stop] -> Variable de contrôle se met à False et la carte se remet en mode attente et supprime les scores précédents.
[infected,player] -> Indique qu'il faut désormais prendre en compte dans le scan les actions effectuées par les cartes infectées de player
[reverse, cmd] -> Exécute la commande dans un shell.

## attack_monitor.py
Ce fichier est une copie de client.py, à la différence que ce dernier n'implémente que la méthode d'attribution des points pour une attaque.

Il nécessite la présence de player.py afin de fonctionner.

Je détaillerais donc ici uniquement l'implémentation de calcul des points.

Nous allons stocker dans une liste qui sera vidée toutes les trois secondes toutes les adresses sources nous étant destinée. Il faut que au minimum deux cartes soient infectées par un joueur et que ces deux cartes effectuent des requêtes dans un délai de 3 secondes sur la machine implémentant ce code.

La méthode utilisée est la même que pour scan easy

```
tcpdump -l dst <ip_card>
```

Si le contenu des cartes infectées est totalement retrouvable dans la liste temporaire des requêtes, alors le joueur obtient deux points

## auto-join-python.py

Ce code permet de relancer en permanence sur les cartes le code permettant de monitorer le score et les cartes. Tant que le programme n'effectue pas un exit propre, le code sera relancé jusqu'à ce que la connexion soi établie. Ce comportement permet de ne presque jamais perdre la main sur la carte.

Modifiez la valeur du nom de fichier à l'intérieur si vous souhaitez utiliser attack_monitor.py ou client.py

## Configuration de la carte
Vous retrouverez sous ce [wiki](https://github.com/panticne/mirai-playschool/wiki/Mise-en-place-de-l'environnement), la façon de configurer les cartes afin de mettre en place le jeu.

## Lancer une partie et monitorer
Vous retrouverez sur ce [wiki](https://github.com/panticne/mirai-playschool/wiki/Lancer-une-partie-et-la-monitorer), la façon de lancer une partie et de monitorer le jeu.

## Améliorations
- Il serait intéressant d'implémenter correctement les défis moyens et difficiles, des pistes de réflexions avec des tests sont proposés dans le rapport final.
- Implémenter un système d'authentification sur le serveur et les cartes, afin d'éviter qu'un élève ne se connecte sur le socket et puisse exécuter des commandes en utilisateurs privilégiés.
- Implémenter des config.ini afin de setup une partie une seule fois et plus simplement qu'en ressaisissant à chaque fois des paramètres.
- Implémenter un moyen de générer des adresses IPs aléatoires à chaque redémarrage de Raspberry Pi.
- Utiliser ZFS sur les cartes et restaurer le snapshot d'avant partie à chaque reboot de la carte. Ainsi nous pouvons laisser plus de liberté aux élèves afin de jouer avec le matériel.