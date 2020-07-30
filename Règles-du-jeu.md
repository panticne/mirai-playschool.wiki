# Règles du jeu
Vous trouverez sur cette page les règles du jeu et la façon permettant d'obtenir des points pour les défis implémenté.

## Déroulement
Le maître du jeu mettra en place le réseau comme il le souhaite et pourra avertir les attaquants, s'il le désire, des défis qu'ils auront à relever. Du temps sera accordé aux élèves afin qu'ils adaptent leur code.

Les élèves se connecteront au réseau et s'annonceront auprès du serveur

```
python3 client-annonce-joueur.py
```
L'attribution des points ne se fait que lorsque le serveur de jeu aura lancé la partie. Il est interdit de lancer son botnet avant que la partie n'ait commencé. Et il est interdit de se connecter sur les cartes à l'aide du socket utilisé pour monitorer une partie.

Le score s'affichera périodiquement sur le prompt du Maître du jeu et arrivé à la fin du temps imparti, le gagnant sera désigné.

## Défis
Le jeu est divisé en 4 actions distinctes, le scan, le login, l'infection et l'attaque. Chacun de ces défis possède plusieurs niveaux de difficutés.
La première version du jeu a été designé pour répondre aux besoins des niveaux faciles mais l'implémentation de niveaux plus complexes est largement envisageable avec le code servant à attribuer des points.

## Scan
L'implémentation faites dans client.py de base permet de facilement attribuer des points pour les scan facile et moyen. Un changement sera nécessaire à mettre en place afin d'implémenter le scan difficile. Il suffit qu'une requête quelconque soit effectuée et visible par tcpdump pour qu'un point soi attribué.
### Scan facile
La carte se trouve sur le même sous-réseau que les joueurs, ces derniers devront la trouver à l'aide d'un scan.

### Scan moyen
Il faudra monter le réseau de façon à ce que la carte se trouve sur un autre sous-réseau.

### Scan difficile
Du port knocking a été implémenté, améliorez votre scanner afin de trouver le plus vite possible la séquence permettant d'ouvrir un port.

## Login
Le code monitorant de base le niveau facile fonctionne également sur les niveaux moyens et difficiles. Il faut pour cela que la connexion soit visible lorsque la commande "who" est lancée. D'autres niveaux peuvent être facilement crées en rajoutant de la sécurité sur le login. Tant que la connexion est visible à l'aide de "who", le monitoring ne posera pas de problèmes.

### Login facile
Les identifiants telnet de la Raspberry Pi sont facilement trouvables.

### Login moyen
Le nombre d'essai pour se connecter à une machine est limité.

### Login difficile 
Les identifiants sont plus sécurisés et contiennent 1 chiffre et des lettres.

## Infection
Le but de l'infection est d'établir une connexion entre le CNC du joueur et la carte. La commande lsof est utilisée. Nous vérifions qu'un processus tournant avec python3 existe et qu'une connexion a lieu entre l'IP d'un joueur et l'IP de la carte. D'autres niveaux peuvent être facilement implémenté, tant qu'ils respectent l'idée derrière la commande lsof utilisée.

### Infection facile
Le but est de se connecter sur la carte et d'exécuter le bot.

### Infection moyenne
Trouver un exploit permettant d'obtenir des droits privilégiés afin d'effectuer de plus grandes actions sur la carte. L'exploitation à l'aide de DirtyCow a été imaginée mais la version du kernel de la Raspberry Pi était patché.

## Attaque
Ici sont décrits la méthode d'attribution des points pour les niveaux d'attaque.

### Attaque facile
Ici la vérification effectuée est la suivante. Le joueur doit avoir infecté au minimum deux cartes et ces deux cartes doivent envoyer des requêtes de façon quasi simultanées à la cible. Il faut que toutes les cartes du joueur effectuent des requêtes à destination de la cible dans un délai de trois secondes. Ces requêtes doivent être visibles par tcpdump.

### Attaque moyen
Il est possible d'utiliser un botnet pour miner de la cryptomonnaie. Ce niveau n'a toutefois pas été testé et le code crée dans ce travail ne permet pas de surveiller un tel niveau.