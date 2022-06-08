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

2 zones et les document + problème interne
# Documentation
# Sécurité