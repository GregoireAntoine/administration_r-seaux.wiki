# Analyse
## Besoins techniques
Le client demande à ce que ses clients et ses partenaires puissent accéder aux différents sites web de la société. Le client demande aussi à ce que ces employés aient accès à leurs boite mail professionnel de n'importe où et par le biais de n'importe quel client mail. Afin de satisfaire le client, il faut mettre en place un serveur NS qui fera office de serveur ayant autorité sur la zone woodytoys.domaineprojetadmin.ovh. Ce serveur devra être accessible depuis internet.

Dans le sous domaine woodytoys.domaineprojet.ovh, je dois mettre en place un DNS permettant plusieurs choses: 
1. Permettre aux utilisateurs externes d'avoir accès au site vitre avec l'adresse "www.woodytoys.domaineprojetadmin.ovh".
2. Permettre aux clients extérieurs d'avoir accès au site de vente de la société qui se trouve à l'adresse "b2b.woodytoys.domaineprojetadmin.ovh".
3. Mettre en place un DNS interne pour les différent appareils présent au sein de l'intranet de la société.

Cela nous donne donc deux zones distinctes. Une ouverte accessible depuis l'internet ( DMZ ) qui comportera donc le site vitrine la base de donnée et le site php, et une seconde accessible seulement par les appareils configuré sur ce réseaux ( Intranet ).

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
* On dispose de d'un SOA ou d'un resolveur DNS.
* Libre.
* Stable.
* Mature.
* plus de documentation disponible que pour PowerDNS
* fournit différents outils facilitant la gestion d’un name serveur tel que nslookup ou dig.


# Configuration
Pour ce qui est de la configuration je vais devoir mettre en place deux zones distinctes comme dit précédemment. 
1. woodytoys.domaineprojetadmin.ovh : Pour les site vitrines et le site b2b accessible depuis l'extérieur.
2. woodytoys.internal : Pour la zone interne.



Dans la zone externe se trouve deux sites webs et une base de donnée. Pour configurer ce dns j'utilise bind9 installé sur mon vps.Mais aussi l'outil webmin qui est un outil très pratique.

Pour la zone interne je vais utiliser des contenairs docker afin de simuler les postes des employés ainsi que un serveur web, une base de donnée et un serveur DNS bind9. Tous les paramètres ip, networks,ports utilisés, les images utilisés tout cela est contenu dans le fichier docker-compose.yml. C'est d'ailleurs dans cette partie que je rencontre encore certains problèmes quant à la résolutions DNS interne.C'est donc cette partie que je présneterai Lundi 13/06/2022.

# Documentation
Commencer d'abord par installer webmin qui sera très pratique. `wget http://prdownloads.sourceforge.net/webadmin/webmin_1.994_all.deb`

Configurer le afin qu'il soit accessible sur le port 10000 de votre vps. 

Pour y accéder introduisez dans l'URL du navigateur votre adresse ip suivie du numéro de port exemple `106.200.21.56:10000`
### DNS externe
1. Installer Bind9 : `sudo apt-get install bind9`
2. installer les outils de vérification pour dns : `sudo apt-get install dnsutils`
3.

### DNS interne
# Sécurité
- Mise en place du DNSSec