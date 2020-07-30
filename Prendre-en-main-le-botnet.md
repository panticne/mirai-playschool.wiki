# Prise en main du botnet
Vous allez avoir dans ce chapitre, une explication concernant le code de cnc.py bruter.py et de loader.py
Pour plus d'informations, n'hésitez pas à aller lire les commentaires présents dans le code. Des commentaires au format docstring ont été implémenté et permette d'expliquer le fonctionnement de chaque méthode.
## Pré-requis
- Exécuter cnc.py sur la même machine que client-annonce-joueur.py
- Python3, pip3 installé
- Serveur web accessible dans le réseau
## cnc.py
Ce fichier représente le serveur de contrôle. C'est lui qui est chargé de commander les bots. Il s'agit d'une version simplifiée de Mirai.

Pour le lancer il faudra saisir la commande
```
pip3 install art
python3 cnc.py
```
Vous arriverez sur le menu qui vous permet de lister l'adresse IP de vos bots et de lancer une attaque _ping attack_.

Rentrons plus en détails.

Un socket va s'ouvrir sur le port 6000. C'est donc sur ce port que vous devrez faire connecter vos bots lorsque ceux-ci auront infectés une machine.

Le CNC va effectuer simultanément trois actions : 
1. Gérer les connexions des bots
2. Permettre à l'utilisateur de saisir des commandes et les envoyer à tous les bots
3. Vérifier l'état de connexion des bots

Des threads sont crées au début du programme afin de permettre ces actions simultanées. Si vous souhaitez implémenter d'autres comportements, comme par exemple : 
- L'accès à une base de données permettant de récupérer des informations sur les bots.
- Créer un point d'accès permettant de partager vos bots avec un camarade de classe.
C'est dans les méthodes create_workers() et create_jobs() qu'il faudra effectuer ces ajouts.

A l'instanciation du serveur, ces méthodes sont appelées, permettant de mettre en place les différents besoins du CNC. Il vous faudra simplement rajouter un thread dans _NUMBER_OF_THREADS_ et de rajouter le numéro de la tâche dans le tableau _JOB_NUMBER_ pour qu'une nouvelle action soit entreprise au lancement de l'application.

Afin d'avertir les bots sur les actions à faire, des requêtes prédéfinies sont envoyés aux bots et parsés par ces derniers. Par exemple pour notifier que nous souhaitons effectuer la _ping attack_ nous allons envoyer à travers le socket et à destination de tous les bots la requête ['ping', target]. Cette requête sera parsée par le bot et ce dernier saura qu'il devra effectuer l'attaque _ping_ sur la cible _target_.

Vous pouvez vous inspirer d'attaques implémentées sur internet pour les implémenter sur vos bots et les lancer à l'aide de votre CNC.

## bruter.py
Cette application est une version simplifiée du bot de Mirai.

Ce bot va effectuer deux actions en parallèles : 
1. Effectuer un scan du réseau en générant des adresses IPs aléatoires.
2. S'annoncer auprès du CNC et attendre ses commandes.

Ce bot se lance à l'aide de la commande 
```
python3 bruter.py <nombres de thread>
```
L'argument < nombres de thread> indique le nombre de thread que nous souhaitons créer afin d'effectuer un scan du réseau.

Ce fichier fonctionne ainsi. Lorsque l'application démarre nous allons effacer le contenu de valid_credentials.txt. Ce fichier contient la liste du précédentes connexions réussis en stockant les informations au format "ip:port user:pass". Pour garder ces informations il est conseillé de copier/coller ce fichier et de l'enregistrer sous un autre nom.

Une liste d'identifiant est écrite en dur dans le code, il s'agit de la liste d'identifiant qui seront testé lors de la connexion en telnet à un hôte découvert.

Une adresse IP est tirée aléatoirement à l'aide de la méthode "get_random_ip()", cette dernière va générer un nombre aléatoire pour compléter l'adresse ip écrite en dur "192.168.1.".
Nous vérifions que cette adresse IP a été scannée pour la première fois, si c'est le cas nous allons initier une connexion et tenter de nous y connecter en tirant un schéma classique des connexions telnet. Nous vérifions par exemple la présence de "ogin" dans la réponse afin de savoir si le prompt nous demander le login (sensible à la casse, voilà pourquoi il faut faire attention à la première lettre du mot).
Dans le cas où nous obtenons "pi@" dans la réponse, cela signifie que nous avons réussi à nous connecter au compte pi.

Dans le cas d'une connexion réussie, les informations de connexion seront stockées au format ip:port user:pass dans le fichier _valid_credentials.txt_.

Et un scan sera effectué jusqu'à ce que toutes les IP soient parcourues.

Pendant ce temps, le bot est capable de recevoir des commandes via le socket ouvert avec le CNC. Les informations qu'il recevra sera des noms d'attaques ainsi qu'une cible.

Il faudra implémenter l'attaque sur le bot et le faire exécuter cette attaque lorsqu'une certaine commande est envoyée par le serveur.

Par exemple, lorsque le serveur envoie ['ping', target], la requête est parsée et va effectuer l'action désignée par 'ping' à destination de la cible _target_. Nous appelons ici la méthode _ping_attack(target)_.

Toutes sortes de choses peuvent êtres faites avec le bot. Seule votre imagination peut vous limiter (et une bonne sécurité..). Vous pourriez par exemple utiliser vos bots afin d'effectuer du minage de cryptomonnaie.

Plusieurs façons sont envisageables pour l'installation du bot sur la cible. Il est possible d'utiliser le loader.py ou de directement mettre en place l'infection lors de l'analyse. Mais si aucune vérification n'est faîtes avant de télécharger le bot, plusieurs instances de bots pourraient tourner sur une même machine.
## loader.py
C'est ce logiciel qui va s'occuper de télécharger le bot sur la cible trouvée lors de la phase de recherche d'hôtes et ainsi d'avoir une liste centralisée. Le loader se lance ainsi
```
python3 loader.py --ip_server <ip du serveur web> --file <fichier contenant les cibles>
```
Il faudra passer en paramètre l'adresse IP de votre serveur web afin de pouvoir effectuer le téléchargement du code bruter.py, il faut également fournir le fichier généré par bruter.py afin de pouvoir se connecter sur nos potentiels futurs bots.

Le loader va aller lire ce qui se trouve dans le fichier et tenter de se connecter sur chaque machine. L'application n'est pas multithreadé, vous pourriez vous baser sur bruter.py afin d'implémenter du multithreading sur le loader.py

Une fois le loader connecté, il va télécharger, à l'aide de wget, votre bot à la ressource _http://<ip_server>/bot.py_, donner les droits d'exécution sur ce fichier et lancer le programme à l'aide de nohup. Une fois ces trois actions effectuées, le loader se déconnecte et passe à la machine suivante.

Dans la solution proposée, aucune information n'est remontée au CNC, il va falloir exécuter manuellement le loader sur la cible infectée afin de pouvoir lui faire infecter une machine trouvée.

## Améliorez votre botnet

Il existe plusieurs architectures de botnet et plusieurs façon d'effectuer une des actions décrites dans ce document. Il serait intéressant d'utiliser le CNC comme chef d'orchestre. Ce dernier repartirait les tâches de façon équitables entre les ressources afin d'optimiser les scans, login, etc. Une implémentation où un bot ne commence pas immédiatement à scanner mais attende que le CNC envoie la requête permettant de commencer un scan avec des paramètres qu'il doit utiliser serait intéressant (fournir une plage d'adresse par exemple).

Vous aurez tous la même base de code, si vous l'utilisez sans la modifier vous ne serez sûrement pas avantagé, au mieux, à égalité avec les autres joueurs. Soyez créatifs et implémentez tout type de solutions. La difficulté peut facilement être implémentée.

Référez vous aux règle du jeu présente dans le wiki afin de savoir de quelle façon implémenter votre botnet afin d'obtenir des points.

