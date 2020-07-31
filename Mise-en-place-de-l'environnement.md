# Mise en place de l'environnement

Le but ici est de vous permettre de créer une première image de votre jeu que vous auriez envie de personnaliser.

## Pré-requis
- Carte Raspberry Pi Zero W [(Digitec)](https://www.digitec.ch/fr/s1/product/raspberry-pi-zero-w-v11-512mb-wlan-bt-bcm283535-cartes-de-developpement-kits-11577811) [(buyzero)](https://buyzero.de/collections/raspberry-pi-zero-kits/products/raspberry-pi-zero-w?variant=38399156114)
- PiBakery [(PiBakery)](https://www.pibakery.org/download.html)
- Un routeur Wi-Fi faisant office de DHCP
- Putty [(Putty)](https://www.putty.org/)
- Contenu du dossier MJ
## Installation

Une fois PiBakery installé, créez votre recette contenant : 
- On First Boot
- Setup WiFi (Saisissez vos identifiants)
- Reboot

Installez la carte avec la version Raspbian Full en spécifiant le chemin vers votre SD Card.

Insérez ensuite votre carte SD dans la Raspberry Pi et branchez là au courant.

Après un instant votre carte sera accessible à son adresse IP via SSH. L'IP peut s'obtenir en observant les IP fournie par votre routeur. Les identifiants de base sont : 
```
pi:raspberry
```
Vous êtes libres de les changer à tout moment.
Une fois connecté,nous allons immédiatement changer le mot de passe root par défaut. Il est conseillé d'utiliser un générateur de mot de passe efficace comme par exemple [keepass](https://keepass.info/).

```
sudo passwd root
```

Saisissez ensuite le mot de passe généré par keepass. Si ce compte tombe entre les mains d'un joueur, la carte devra être réinstallée.

Une fois le mot de passe changé, vous êtes libres d'installer ou non telnet. L'implémentation actuellement fournie permet à Mirai d'uniquement se connecter via telnet.
```
sudo apt-get update
sudo apt-get install telnetd
sudo /etc/init.d/openbsd-inetd restart
```

Vous allez ensuite vous connecter en root sur la carte et saisir le mot de passe du compte root

```
su
```

Vous pouvez télécharger les codes : 
- client.py
- auto-join-python.py
- player.py

dans le répertoire **/root** 

Il vous faudra modifier l'adresse écrite en dur dans le fichier client.py. Modifiez : 
- client.py à la ligne 24 en modifiant la valeur de la variable host pour y insérer celle de votre serveur de jeu.

Nous allons ensuite créer une cron à l'aide de la commande
```
crontab -e
```
Sélectionnez l'outil de votre choix et ajoutez les deux lignes suivantes : 
```
@reboot python3 /root/auto-join-python.py &
@reboot rm /home/pi/*
```
Installez par la suite tcpdump et lsof
```
sudo apt-get install tcpdump
sudo apt-get install lsof
```
Afin d'éviter que l'élève se connectant sur la carte fasse beaucoup de dégât, nous limiterons les actions de ce dernier en cherchant à l'empêcher de supprimer l'exécution de l'application client.py et en l'empêchant de modifier la configuration de la carte. Il pourra kill ses processus mais pas ceux de root.

Pour s'y faire nous allons laisser à pi les droits en écriture uniquement sûr ses dossiers et les supprimer à chaque reboot à l'aide du cron crée précédemment. Nous évitons ainsi que des fichiers de parties précédentes restent le long des parties.

Plus vous laisserez de droit à l'utilisateur, plus vous vous exposerez à une perte de contrôle de la carte.

Dans la configuration de mon laboratoire, j'ai retiré les droits sudo à pi et modifié ses droits dans le sudoers.

```
deluser pi sudo
```
Puis les droits sudo de pi ont été retiré du fichier sudoers

```
visudo
```
Et retirez la ligne ***includedir /etc/sudoers.d***.

L'utilisateur pi n'aura ainsi plus de droits privilégiés sur les commandes.

Cette version de configuration est celle utilisée lors des différents tests lors de ce travail. Vous êtes libres de les modifier, étoffer et de commit toute proposition améliorant la configuration de la carte.

Vous pouvez ensuite créer une image de la carte que vous venez de configurer et la déployer sur toutes vos autres cartes.

Afin de monitorer l'attaque, installez le fichier _attack_monitor.py_ sur la carte à la place de client.py et modifiez la valeur de la variable _filename_ dans auto-join-python.py pour donner le nom de attack_monitor.py