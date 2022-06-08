## Analyse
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
### installation 
1. mettre à jour son vps avec la sommande `sudo apt update`
2. installer apache2 avec la commande `sudo apt install apache2`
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

## Documentation

## Sécurité