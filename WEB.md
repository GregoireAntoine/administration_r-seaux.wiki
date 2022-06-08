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
                



# Documentation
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
* Configuration base de données
* configuration des serveurs web
* Mettre en place communication entre base de donnée et les sites php.

# Sécurité
* Écoute des informations échangés entre le client et le serveur,
* Injection de code SQL à l'aide de l'url ou de la modification des elements du site,
* Accès au fichiers du site/base de données par des personnes non-autorisés,
* Attaques DDoS.

## Solutions 
### HTTPS
Pour sécuriser la communication entre le serveur et le client, l'utilisation d'HTTPS est indispensable. Pour ça, il faut que le port écoute uniquement sur le port 443 et non plus sur le port 80. Ensuite, à l'aide de certbot et d'un certificat venant de "Let's Encypt" il faut générer et rennouveler régulièrement le certificat SSL. Malheureusement je n'ai pas réussi à recevoir à temps un certificat de ce genre.

# Sources 
https://blog.netwrix.fr/2018/07/04/les-10-types-de-cyberattaques-les-plus-courants/#Attaque%20de%20l'homme%20au%20milieu%20(MitM)