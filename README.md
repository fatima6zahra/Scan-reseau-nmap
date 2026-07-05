# Scan réseau – Nmap

Projet de cybersécurité consistant à réaliser un scan réseau à l'aide de l'outil Nmap afin d'identifier les ports ouverts, les services actifs et d'analyser les risques de sécurité associés.

## Objectif

L'objectif de ce projet est de réaliser un scan réseau d'une machine locale à l'aide de Nmap afin d'identifier les ports ouverts et les services actifs. Cette analyse permet de mieux comprendre l'exposition du système et de détecter les points potentiellement vulnérables.

Le projet vise également à :

- cartographier les services accessibles depuis le réseau
- analyser les risques associés aux ports ouverts
- identifier les services sensibles pouvant être exploités par un attaquant
- comprendre la notion de surface d'attaque d'un système

Ce travail s'inscrit dans une démarche de cybersécurité visant à renforcer la sécurité du système en détectant les failles potentielles et en proposant des axes d'amélioration.

## Outil utilisé

Nmap (Network Mapper) est un outil de scan réseau largement utilisé en cybersécurité pour la découverte et l'analyse des systèmes connectés à un réseau. Il permet de :

- détecter les hôtes actifs sur un réseau
- identifier les ports ouverts et fermés
- déterminer les services en cours d'exécution (ex : HTTP, MySQL, RDP)
- analyser les versions des services afin de détecter d'éventuelles vulnérabilités

Dans ce projet, Nmap a été utilisé via l'interface Zenmap pour scanner la machine locale (127.0.0.1) afin d'identifier les services exposés et d'évaluer les risques de sécurité associés.

## Méthodologie

Avant de lancer le scan, il est nécessaire de définir la cible, c'est-à-dire l'adresse IP de la machine à analyser. Dans ce projet, le choix s'est porté sur l'adresse suivante :

```
127.0.0.1
```

Cette adresse correspond à l'adresse locale de la machine (localhost), ce qui signifie que le scan est réalisé sur le système lui-même.

Commande utilisée (profil "Intense scan" de Zenmap) :

```bash
nmap -T4 -A -v 127.0.0.1
```

## Résultats du scan

Après avoir lancé le scan, Nmap a identifié les ports ouverts ainsi que les services et versions associés :

```
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
445/tcp  open  microsoft-ds?
1521/tcp open  oracle-tns    Oracle TNS listener
2030/tcp open  oracle-mts    Oracle MTS Recovery Service
3306/tcp open  mysql         MySQL 8.0.41
3389/tcp open  ms-wbt-server
5500/tcp open  ssl/http      Oracle XML DB Enterprise Edition httpd
```

### Identification des services

| Port | Service | Description |
|------|---------|-------------|
| 135/tcp | msrpc | Microsoft RPC |
| 445/tcp | microsoft-ds (SMB) | Partage de fichiers Windows |
| 1521/tcp | oracle-tns | Oracle TNS Listener |
| 2030/tcp | oracle-mts | Oracle MTS Recovery Service |
| 3306/tcp | mysql | Base de données MySQL |
| 3389/tcp | ms-wbt-server (RDP) | Remote Desktop Protocol |
| 5500/tcp | ssl/http | Oracle XML DB (HTTP) |

Ces informations sont directement fournies par Nmap grâce à ses fonctionnalités de détection de services et de versions.

## Analyse de sécurité

Le scan a révélé plusieurs services actifs sur la machine locale, dont certains présentent un niveau de risque notable :

- Port 3389 (RDP) : point d'accès critique, souvent ciblé par des attaques de type brute force.
- Ports 3306 et 1521 : exposent des bases de données (MySQL, Oracle), ce qui peut représenter un risque en cas de mauvaise configuration.
- Port 445 (SMB) : service sensible, fréquemment exploité dans des attaques réseau (ex : EternalBlue).

## Conclusion

Ce projet a permis d'identifier les services exposés sur une machine et de comprendre les risques associés à chacun d'eux. Il met en évidence l'importance de limiter le nombre de ports ouverts, de sécuriser les accès aux services sensibles (RDP, SMB, bases de données) et de maintenir les systèmes à jour afin de réduire les risques de compromission.

## Compétences démontrées

Nmap, Zenmap, scan de vulnérabilités, analyse de surface d'attaque, sécurité réseau.
