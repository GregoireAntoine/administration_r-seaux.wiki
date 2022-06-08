# Analyse
## Besoins techniques
Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web de la société. Afin de satisfaire le client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone woodytoys.domaineprojetadmin.ovh. Ce serveur devra être accessible depuis internet.

Dans le sous-domaine woodytoys.domaineprojet.ovh, je dois mettre en place un DNS permettant plusieurs choses: 
1. Permettre aux utilisateurs externes d'avoir accès au site vitrine avec l'adresse "www.woodytoys.domaineprojetadmin.ovh".
2. Permettre aux clients extérieurs d'avoir accès au site de vente de la société qui se trouve à l'adresse "b2b.woodytoys.domaineprojetadmin.ovh".
3. Mettre en place un DNS interne pour les différents appareils présents au sein de l'intranet de la société.

Cela nous donne donc deux zones distinctes. Une ouverte accessible depuis l'internet ( DMZ ) qui comportera donc le site vitrine, la base de données et le site php, et une seconde accessible seulement par les appareils configurés sur ce réseau ( Intranet ).

Schéma prototype
![Image schéma prototype](https://github.com/GregoireAntoine/administration_r-seaux/blob/main/sch%C3%A9ma%20admin.PNG)


## Solutions Possibles
| Solutions possibles  | Prix | DNSSEC | Serveur Récursif | Serveur Autoritaire | Popularité  | Documentation| 
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Unbound | Gratuit  | OUI | OUI | Partiel | Populaire mais recommandé pour des projets spéciaux |Riche| 
| PowerDNS  | Gratuit  | OUI | OUI | OUI |  Populaire| Moins riche | 
| Bind9 | Gratuit  | OUI | OUI | OUI | Le plus populaire| Riche | 
|pdnsd| Gratuit |NON| OUI | Partiel | Moyenne | Peu lisible |
## Solution Retenue
Bind9 

* Technologie la plus utilisée dans le monde actuellement contrairement à PowerDNS.
* Gratuit.
* On dispose d'un SOA ou d'un resolveur DNS.
* Libre.
* Stable.
* Mature.
* plus de documentation disponible que pour PowerDNS
* fournit différents outils facilitant la gestion d’un name serveur tel que nslookup ou dig.


# Configuration
Tout d'abord se rendre sur la page de ovh/web cloud et introduire ceci dans la zone DNS de votre nom de domaine : `ns.woodytoys IN A 176.96.231.219` et `woodytoys IN NS ns.woodytoys.domaineprojetadmin.ovh.` 

Pour ce qui est de la configuration, je vais devoir mettre en place deux zones distinctes comme dit précédemment. 
1. woodytoys.domaineprojetadmin.ovh : Pour les sites vitrine et le site b2b accessible depuis l'extérieur.
2. woodytoys.internal : Pour la zone interne.



Dans la zone externe se trouvent deux sites web et une base de données. Pour configurer ce dns, j'utilise bind9 installé sur mon vps mais aussi l'outil webmin qui est un outil très pratique.

Pour la zone interne, je vais utiliser des contenairs docker afin de simuler les postes des employés ainsi qu'un serveur web, une base de données et un serveur DNS bind9. Tous les paramètres ip, networks,ports utilisés, les images utilisées sont contenus dans le fichier docker-compose.yml. C'est d'ailleurs dans cette partie que je rencontre encore certains problèmes quant à la résolution DNS interne. Souhaitant encore approfondir cette partie, je profite de l'assouplissement des modalités et j'y travaillerai donc encore jusqu'au lundi 13 juin.

# Documentation
Commencez d'abord par installer webmin qui sera très pratique.  

`wget http://prdownloads.sourceforge.net/webadmin/webmin_1.994_all.deb`

ensuite `dpkg --install webmin_1.994_all.deb`

Configurez-le afin qu'il soit accessible sur le port 10000 de votre vps. 

Pour y accéder, introduisez dans l'URL du navigateur votre adresse ip suivie du numéro de port exemple `106.200.21.56:10000`

### DNS externe

1. Installez Bind9 : `sudo apt-get install bind9`
2. Installez les outils de vérification pour dns : `sudo apt-get install dnsutils`
3. Rendez-vous sur webmin, connectez-vous et allez dans file manager à l'adresse `etc/bind/`
4. Vous trouverez plusieurs dossiers dont 2 qui vous intéressent. 
> * named.local qui contiendra les zone que vous voulez crer au sein de votre entreprise.
> * named.conf.default-zones qui contiendra les zones définies en renseignant le chemin vers le fichier de zone. ils servent de base technique pour l'enregistrement des informations DNS d'une zone. Il s'agit de fichiers textes enregistrés dans le système de fichiers d'un serveur. Nous verrons comment les générer au point 5.
> * named.conf.local fichier qu'il ne faut pas toucher
> * named.conf.options fichier où vous devrez modifier dnssec-enable no; en dnssec-enable yes;



5. Vous devez aussi créer les zone `woodytoys.domaineprojetadmin.ovh` et `woodytoys.internal ( pour le DNS interne )` dans l'outil bind9 présent sur webmin. Vous devrez renseigner les adresses IP et nameserveur pour ce SOA
6. Rendez-vous dans l'outil Apache de webmin et créez un virtualhost par site web externe. Vous devrez renseigner le chemin de vos index web `/var/www/woodytoys.com/index.html` et `/var/www/woodytoys.com/b2b/index.php`. Le serveur Name ainsi que le serveur alias. 

Lorsque vous pensez avoir fini votre configuration ou fini de la modifier , vous devez redémarrer bind9 afin de faire appliquer les nouveaux éléments de la configuration : `sudo service bind9 restart`


### DNS interne

1. mettre à jour votre vps : `sudo apt update`
2. installer les paquets pré-requis pour docker : `sudo apt-get install  curl apt-transport-https ca-certificates software-properties-common`
3. ajouter la clé gpg et le dépot docker : `url -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -` `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
4. mettre à jour : `sudo apt update`
5. installer docker : `sudo apt install docker-ce`
6. mettre à jour : `sudo apt update` 
7. Vous devez installer 3 images depuis le doker-hub qui sont "ubuntu" pour simuler les postes des employés,internetsystemsconsortium/bind9:9.16 pour le dns interne et mariadb pour la base de données interne grâce à la commande `docker pull <Nom_image>` Sans cela, impossible de continuer.
8. Une fois les images bien récupérées, il vous faudra construire/récupérer un fichier docker-compose qui se trouvera à la racine de votre projet. (point que je désire encore affiner jusque lundi car la résolution DNS interne n'est pas encore totalement parfaite.)  
9. Une fois ce fichier construit, il vous faudra démarrer les containers : docker-compose up qui démarrera tous les services présents dans le fichier `docker-compose.yml` en créant les réseaux pour chacun des services. Les images seront alors construites avec les différents paramètres du fichier `docker-compose.yml`.
10. Il faut vous connecter au poste client créé grâce à la dernière action et vérifier que l'ensemble tourne parfaitement. 
# Troubleshooting
###   Procédures et collecte d'information
installer dns-utils
En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :
* Par défaut les logs de BIND9 sont envoyés dans /var/log/syslog et /var/log/daemon.log, avec le préfixe [mono]named[/mono] qui est le nom du processus. Mais aussi écrit dans le fichier /var/log/daemon.log
* utiliser l'outil nslookup.
1.  Afficher les enregistrements NS du domaine  `nslookup -type=ns [domain-name]`
2. Afficher les enregistrements MX des domaines `nslookup -type=mx [domain-name]`
3. Effectuer une recherche DNS inversée `nslookup [ip-address]`
4. Afficher les enregistrements SOA `nslookup -type=soa [domain-name]`
5. Afficher tous les enregistrements `nslookup -type=any [domain-name]`
6. Afficher les informations sur un serveur de noms spécifique `nslookup [domain-name] [name-server]`
7. Interroger un port non par défaut `nslookup -port=[port-number] [domain-name]`
8. Afficher les informations de débogage `nslookup -debug [domain-name]`


# Sécurité DNS  
### Principe de base 
1. Gardez son service toujours à jour. 
2. Mettre en place des mots de passe robuste pour accéder au vps. 
3. Mise en place du DNSSec
4. Utiliser HTTPS pour sécuriser la connexion du client au serveur.

## DDOS 
Une attaque DDoS consiste à inonder un site web de requêtes pendant une courte période, dans le but de le submerger et de le faire planter. L’élément « distribué » signifie que ces attaques proviennent de plusieurs endroits en même temps, par rapport à un DoS qui provient d’un seul endroit.

### Solutions 
Empêcher le serveur DNS à répondre à des requêtes récursives.
Pour ce faire, il faut : `recusrion no`

## Transfert de Zone
Pour éviter qu'un autre serveur puisse répondre à des requêtes venant de cette zone, il faut bloquer le transfert de zone.
### Solutions 
`allow-transfer { none; };`

# Source 
* https://kinsta.com/fr/blog/attaques-ddos/#:~:text=DDoS%20signifie%20d%C3%A9ni%20de%20service,et%20de%20le%20faire%20planter.
* https://fr.wikipedia.org/wiki/Transfert_de_zone_DNS
* https://developers.google.com/search/docs/advanced/security/https?hl=fr
* https://www.ionos.fr/digitalguide/serveur/know-how/zone-dns/#:~:text=Le%20fichier%20de%20zone%20DNS,de%20fichiers%20d'un%20serveur.
* https://www.debian-fr.org/t/bind9-mais-ou-sont-ses-fichiers-logs/63863
* https://phoenixnap.com/kb/nslookup-command