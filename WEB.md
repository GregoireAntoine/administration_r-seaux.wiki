# Analyse
La société Woodytoys souhaite avoir un site vitrine sur l'adresse public www.woodytoys.be visitable par tout le monde. Mais aussi un site connecté avec une base de donnée pour ces clients. Celui-ci sera accessible sur l'adresse public b2b.woodytoys.be. mais aussi un site php disponible en intranet par les employés de la société

### Pour réussir à mettre en place tout cela il nous faut : 
* Un logiciel pouvant gérer une base de donnée.
* Un logiciel permettant de contenir des sites web.
* un serveur connecté à internet, et accessible depuis internet.
* que l'adresse des sites web soit connus des DNS.

## Solutions possibles
Nginx ou Apache2

Apache2 : Apache est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web à travers le monde. Le nom officiel est Serveur Apache HTTP et il est maintenu et développé par Apache Software Foundation.

Nginx : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse écrit par Igor Sysoev, dont le développement a débuté en 2002 pour les besoins d'un site russe à très fort trafic.

|| Apache2 | Nginx |
| ------------- | ------------- | ------------- |
|System supporté | TOUS | Windows, macos, Linux|
|Popularité | Popularité++, considéré comme la solutions de base| Popularité++, considéré comme la solutions standard en devenir|
|Prix | Gratuit |Gratuit|
|Documentation| Très complète | Complète |
|Configuration| Facile à configurer même en profondeur | Simple au début mais plus complexe pour les modules|
|Authentification accès base| OUI | OUI |
|SSL/TLS| OUI | OUI |


## Choix : Apache2
* Le plus utilisé au monde.
* Stable.
* Gratuit et facile à installer
* Facilité de pousser son utilisation 
## BDD : Mysql

## Configuration
La configuration d'apache2 est assez facile. 

Pour les fichiers qui composeront les sites web ils faut les mettre dans les dossier b2b,woodytoys.com et b2b_internal 
var/

    | _ www/
	    | _ woodytoys.com/
                | _ b2b/
                       | _ index.php
                | _ b2b_internal/
                       | _ index.php
                | _ index.html
                



# Documentation web
## installation 
1. mettre à jour son vps avec la sommande `sudo apt update`
2. installer apache2 avec la commande `sudo apt install apache2`
3. Créer fichier index.html et index.php
3. se rendre dans la directory `/var/www/` y créer une directory woodytoys.com dans celle-ci créer une directory b2b et un autre b2b_internal comme suit 


var/

    | _ www/
	    | _ woodytoys.com/
                | _ b2b/
                       | _ index.php
                | _ b2b_internal/
                       | _ index.php
                | _ index.html
                

4. définir les Virtualhosts dans apache2 sur webmin avec pour le site vitrine et le site b2b externe aucunes restriction d'IP mais pour le site interne il faut restreindre les adresses IP qui ont accès au site web interne.


### Etat d'avancement 
* Création de la page php (b2b interne et externe)
* Création de la page html (www)
* configuration des serveurs web
* Mettre en place communication entre base de donnée et les sites php.

## Documentation BDD
* Mettre à jour son vps : `sudo apt update`
* Installer Mysql : `sudo apt install mysql-server`
* Initialiser me script de sécurité : `sudo mysql_secure_installation`
* Réglage de l’authentification et des privilèges de l’utilisateur : `sudo mysql` ensuite `mysql> SELECT user,authentication_string,plugin,host FROM mysql.user;`
* Ajout user : `mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';`
* Recharger les tables d’attributions et d’appliquer les nouvelles modifications : `FLUSH PRIVILEGE;`
* Créer DATABASE : `CREATE DATABASE db_name;`
* Créer table dans la base de données : `CREATE TABLE nom_de_la_table
(
    colonne1 type_donnees,
    colonne2 type_donnees,
    colonne3 type_donnees,
    colonne4 type_donnees
)`
* Ajouter élément dans la table : `INSERT INTO table (nom_colonne_1, nom_colonne_2, ...
 VALUES ('valeur 1', 'valeur 2', ...)`

### Etat d'avancement 
* Mise en place de la base de données
* Communication entre base de données et page php 

# Sécurité
1. DDOS
* Attaque TCP SYN flood
* Attaque Smurf
* Ping of death
2. MITM
3. Attaques phishing et spear phishing
4. Attaque par injection SQL

## Solutions 
### Attaque ping of death
Les attaques ping de la mort peuvent être bloquées à l’aide d’un pare-feu qui vérifie la taille maximale des paquets IP fragmentés.
### Attaque Smurf
désactivez les diffusions dirigées par IP vers les routeurs
### Attaque TCP SYN flood 
Placez les serveurs derrière un pare-feu configuré pour bloquer les paquets SYN entrants.

Augmentez la taille de la file d’attente de connexion et diminuez le délai d’attente pour les connexions ouvertes.

### MITM
Il n’existe actuellement pas de technologie unique ni de configuration unique permettant de prévenir toutes les attaques de l’homme du milieu. En général, le chiffrement et les certificats numériques offrent une protection efficace contre les attaques de ce type

### Attaques phishing et spear phishing
Esprit critique 
Analyse des en-têtes des e-mails

### Attaque par injection SQL
Valider les données saisies au niveau de l’application.
Ecrire un code assez robuste dans la base de données afin d'éviter un maximum d'attaque basiques.



En général la principale sécurité aux attaques les plus courantes sont le sens de l'esprit critique et d'analyse ainsi que d'avoir un mot de passe robuste et différent pour chaque interface.

## Erreurs fréquentes
* Problèmes dans le code de la page web.
* Oublie du point virgule dans les commande mysql.
* Mauvaise configuration d'un VirtualHost.
* Si problème de connection à la base de données possiblement mauvais indication dans le fichier php.

# Sources 

https://sql.sh/cours/create-table

https://www.digitalocean.com/community/tutorials/comment-installer-mysql-sur-ubuntu-18-04-fr

https://blog.netwrix.fr/2018/07/04/les-10-types-de-cyberattaques-les-plus-courants/#Attaque%20de%20l'homme%20au%20milieu%20(MitM)