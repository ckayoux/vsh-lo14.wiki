<details>
<summary>

#  Introduction

</summary>

* Outil de gestion d'archives orienté client / serveur
* Intégralement écrit en `bash`
* Utilise `netcat` pour la communication entre deux hôtes
* Un même script pour le client et pour le serveur : `vsh.sh`

</details>
<details>
<summary>

# Fonctionnalités

</summary>
<details>
<summary>

## Côté serveur

</summary>

<details>
<summary>

### Ecoute sur un ou plusieurs ports

</summary>

Le serveur se tient prêt à recevoir des connexions clientes et à traiter leurs commandes.
+ Usage : `vsh -listen <(port|plage-de-ports)...>`
+ Pour arrêter l'écoute : `stop`
+ Exemple : `vsh -listen 9990 9991-9999`
+ Ports réservés (`< 1023`) inutilisables
+ Ignore ports invalides
</details>

</details>

<details>
<summary>

## Côté client

</summary>
<details>
<summary>

### Connexion au serveur

</summary>

Réalisée automatiquement à l'exécution d'une commande client.

+ Exemple : `vsh -list localhost 9990`
Se connecte au serveur `localhost` sur le port `9990`
+ Connexion refusée si un autre client est connecté sur le même port
	+ Exemple : lancer dans deux émulateurs de terminaux différents :
		+  `vsh -browse 93.10.66.136 9990 toto`
		+  `vsh -browse 93.10.66.136 9990 toto`
+ Connexion refusée si le serveur est introuvable ou n'écoute pas sur le port demandé
	+ Exemples : `vsh -list localhost 42` ; `vsh -list toto 9999`

</details>

<details>
<summary>

### Création d'une archive

</summary>

Créée une archive de l'arborescence du répertoire de travail sur un serveur distant
+ Usage : `vsh -create <serveur> <port> <nom_archive>`
+ Exemple : `cd $arborescence && vsh -create localhost 9990 toto`
Créée une archive nommée `toto` sur le serveur `localhost` à partir d'`$arborescence`.
+ Conserve les droits attribués aux éléments
+ Archive créée localement puis transférée au serveur

</details>

<details>
<summary>

### Listage des archives

</summary>

Liste les archives présentes sur un serveur distant
+ Usage : `vsh -list <serveur> <port>`
+ Exemple : `vsh -list 93.10.66.136 9990`
Liste les archives du serveur `93.10.66.136`.
+ Archives stockées au format `.sos` dans le dossier `archives` du serveur à la racine du logiciel

</details>

<details>
<summary>

### Parcours d'une archive

</summary>

Navigue dans une archive présente sur un serveur distant
+ Usage : `vsh -browse <serveur> <port> <nom_archive>`
	+ `pwd` : afficher le répertoire de travail
	+ `cd` : changer de répertoire de travail
		+ `cd \` : aller à la racine de l'archive
		+ `cd \dossier\` : déplacement par chemin absolu
		+ `cd ..` : aller au dossier parent, s'il existe
		+ `cd sous-dossier` :  déplacement par chemin relatif
		+ La cible ne peut être un fichier
	+ `ls` : lister le contenu d'un répertoire
		+ `ls` : lister le contenu du répertoire courant
		+ `ls -l` : afficher également les droits et la taille du contenu
		+ `ls -a` : affichier également les fichiers cachés
		+ `ls -l \dossier` : afficher le contenu de `dossier` en détails
	+ `cat` : affiche le contenu d'un fichier
		+ `cat \toto.txt` : affiche le contenu de `\toto.txt`
		+ La cible ne peut être un répertoire
	+ `mkdir` : créée un répertoire
		+ `mkdir \test1`
		+ `mkdir -p \test1\test2\test3` : créée également ses répertoires parents s'ils n'existent pas
		+ Attribue toujours les droits `rwxr-xr-x` au nouveau répertoire
	+ `touch` : créée un fichier vide
		+ `touch \titi.txt` : créée `titi.txt`
		+ Attribue toujours les droits `rwxr-xr-x` au nouveau fichier
	+ `rm` : supprime un élément
		+ La cible peut être un répertoire ou un fichier
	+ `stop` : quitte le mode navigation et se déconnecte
		+ aliases : `dc | disconnect | exit`
			
+ Exemple : `vsh -browse 93.10.66.136 9990 toto`
	+ `pwd`
	+ `cd \dossier`
	+ `ls`
	+ `cd sous-dossier`
	+ `pwd`
	+ `cd fichier`
	+ `cd \`
	+ `ls -al`
	+ `cd \dossier\sous-dossier`
	+ `cd ..`
	+ `pwd`
	+ `mkdir \test1`
	+ `mkdir \test1`
	+ `ls \test1`
	+ `mkdir -p \test1\test2\test3`
	+ `cd \test1\test2\test3`
	+ `touch titi.txt`
	+ `touch .titi-caché.txt`
	+ `ls`
	+ `ls -al`
	+ `rm .titi-caché.txt`
	+ `ls -al`
	+ `cd \`
	+ `rm test1`
	+ cd ..
	+ cd totos
	+ ls
	+ cat toto1.txt
	+ cat toto19.txt
	+ cat toto1.txt toto2.txt toto3.txt
	+ cd \
	+ ls -a
	+ cat .fichier_discret
	+ touch .dossier_discret\.fichier_bien_planqué
	+ ls .dossier_discret\
	+ `dc`

+ Il est interdit de parcourir une archive déjà en train d'être parcourue ou extraite (exclusion mutuelle)
	+ Exemple : lancer dans deux émulateurs de terminaux différents :
		+  `vsh -browse 93.10.66.136 9990 toto`
		+  `vsh -browse 93.10.66.136 9991 toto`
	+ Exemple : lancer dans deux émulateurs de terminaux différents :
		+  `vsh -browse 93.10.66.136 9990 toto`
		+  `vsh -browse 93.10.66.136 9991 titi`

</details>

<details>
<summary>
	
### Extraction d'une archive

</summary>

Restitue dans le répertoire de travail l'arborescence contenue dans une archive distante
+ Usage : `vsh -extract <serveur> <port> <nom_archive>`
+ Exemple : `cd $bureau && vsh -extract localhost 9990 toto`
+ Les droits des éléments extraits seront les mêmes que dans l'archive.
+ Les fichiers déjà présents dans l'arborescence locale seront remplacés 
+ La commande peut être appelée à la racine de la machine locale pour restituer l'arborescence originelle.
	+ Le programme a besoin des droits d'écriture, et devra sûrement être exécuté en tant que `root`. L'utilisateur appelant sera tout de même propriétaire de l'arborescence résultante.
	+ Exemple :  `cd / && sudo vsh -extract localhost 9990 toto`
+ Il est interdit d'extraire une archive en train d'être parcourue (exclusion mutuelle)
	+ Exemple : lancer dans deux émulateurs de terminaux différents :
		+  `vsh -browse 93.10.66.136 9990 toto`
		+  `vsh -extract 93.10.66.136 9990 toto`
</details>
</details>
</details>
