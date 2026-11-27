# Troubleshooting DNS 1 : les clients ne parviennent pas à résoudre les noms de woodytoys.lab

- **Auteur** : Louis Degand
- **Date** : 26/11/2026
- **Usage des IAGs** : orthographe, mise en page et reformulation du rapport (voir [section 5](#5-usage-des-iags))

---

## Sommaire

1. [Bug Report](#1-bug-report)
2. [Collecte des symptômes](#2-collecte-des-symptômes)
3. [Identification et description du problème](#3-identification-et-description-du-problème)
4. [Proposition de solution](#4-proposition-de-solution)
5. [Usage des IAGs](#5-usage-des-iags)

---

## 1. Bug Report

### Système

- **Environnement** : projet GNS3 `Labo-Admin-I-2024-troubleshooting-dns-1`, GNS3 2.2.49 sur Ubuntu (VM VMware Workstation).
- **Réseau** `woodytoys.lab` : `192.168.0.0/24`, passerelle `router` en `192.168.0.254`.
- **Serveurs** (adressage statique) :

| Machine  | IP          | Rôle                                                   |
|----------|-------------|--------------------------------------------------------|
| dhcp     | 192.168.0.1 | Serveur DHCP (isc-dhcp-server, `dhcpd`)                |
| resolver | 192.168.0.2 | DNS récursif (BIND9, `named`)                          |
| soa      | 192.168.0.3 | DNS autoritaire pour `woodytoys.lab` (BIND9, `named`)  |
| www      | 192.168.0.4 | Serveur web                                            |
| mail     | 192.168.0.5 | Serveur mail                                           |

- **Clients** `direction` et `atelier` : Ubuntu 20.04 (DiG 9.18.28-0ubuntu0.20.04.1), configuration IP par DHCP.

<img width="1478" height="954" alt="Capture d&#39;écran 2026-11-27 082321" src="https://github.com/user-attachments/assets/29fcc61a-27d7-4624-bd70-eb3dde2717fe" />

### Circonstances

1. Démarrage de tous les nœuds du projet.
2. Démarrage des services : `dhcpd` sur dhcp, `named` sur resolver et sur soa.
3. Sur le client `direction`, obtention d'une configuration IP par DHCP (`dhclient`).
4. Résolution du nom d'un serveur interne : `dig www.woodytoys.lab`.

### Bug observé

- **Résultat attendu** : le resolver répond `NOERROR` avec l'enregistrement `www.woodytoys.lab. IN A 192.168.0.4`.
- **Résultat obtenu** : le resolver répond `status: REFUSED`, sans aucune réponse, avec l'avertissement `recursion requested but not available`. Aucun nom ne peut être résolu par les clients.

---

## 2. Collecte des symptômes

### 2.1 netstat : les services sont-ils à l'écoute ?

- **Machines** : dhcp, resolver, soa
- **Commande** : `netstat -tulpn` (TCP + UDP, sockets en écoute, ports numériques, processus associé)
- **Output attendu** :
  - dhcp : `dhcpd` en écoute sur UDP 67 ;
  - resolver et soa : `named` en écoute sur le port 53 en UDP **et** TCP, sur l'IP du LAN (et pas uniquement sur `127.0.0.1`).
- **Output obtenu** :

**dhcp**

```
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
udp        0      0 0.0.0.0:67              0.0.0.0:*                           527/dhcpd
```

**soa**

```
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      570/named
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      570/named
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      570/named
tcp6       0      0 ::1:953                 :::*                    LISTEN      570/named
udp        0      0 192.168.0.3:53          0.0.0.0:*                           570/named
udp        0      0 127.0.0.1:53            0.0.0.0:*                           570/named
```

**resolver**

```
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 192.168.0.2:53          0.0.0.0:*               LISTEN      566/named
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      566/named
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      566/named
tcp6       0      0 ::1:953                 :::*                    LISTEN      566/named
udp        0      0 192.168.0.2:53          0.0.0.0:*                           566/named
udp        0      0 127.0.0.1:53            0.0.0.0:*                           566/named
```

- **Analyse** : l'output obtenu correspond à l'output attendu. `dhcpd` écoute sur UDP 67 sur toutes les interfaces. Les deux `named` écoutent sur le port 53 en UDP et TCP sur leur IP LAN. Le port 953 (rndc) n'est ouvert qu'en local, ce qui est normal.

> **Conclusion** : les services tournent et sont joignables. Le problème ne vient ni d'un service arrêté, ni d'une mauvaise interface d'écoute.

### 2.2 Wireshark : configuration reçue par le client via DHCP

- **Lien** : direction eth0 ↔ Switch
- **Filtre** : `dhcp`
- **Action déclenchée** : sur direction, `dhclient -r` puis `dhclient`
- **Output attendu** : échange complet Discover / Offer / Request / ACK. Dans l'ACK : option 3 (Router) = `192.168.0.254`, option 6 (DNS) = `192.168.0.2`, option 15 (Domain Name) = `woodytoys.lab`.
- **Output obtenu** :

<img width="1396" height="140" alt="image" src="https://github.com/user-attachments/assets/1a4ab9d9-2f39-440f-aa38-a957e80091c7" />
<img width="488" height="222" alt="image" src="https://github.com/user-attachments/assets/59b575e8-30a4-4473-aafe-e5e497f68379" />


- **Analyse** :
  - paquet 13 : Discover depuis `0.0.0.0` vers le broadcast ;
  - paquet 14 : ARP du serveur dhcp, qui vérifie que `192.168.0.12` est libre ;
  - paquet 15 : Offer de `192.168.0.1` pour `192.168.0.12` ;
  - paquets 18-19 : Request puis ACK ;
  - paquets 22-23 : ping du serveur vers `.12`, avec réponse.

  L'ACK contient Router = `192.168.0.254`, Domain Name = `woodytoys.lab` et DNS = `192.168.0.2`.

> **Conclusion** : le DHCP fonctionne et distribue le bon serveur DNS. Il est hors de cause.

*Remarque annexe* : des ARP « Tell 192.168.0.10 » ainsi que des ICMP Redirect et Host unreachable sont émis depuis la même MAC que direction (`8e:a7:a3:8d:5b:84`). direction semble donc porter une seconde adresse, `192.168.0.10`, en plus de celle obtenue par DHCP. Ce point n'explique pas le bug DNS, mais il mérite d'être signalé.

### 2.3 dig : test de résolution depuis le client

- **Machine** : direction
- **Commande** : `dig www.woodytoys.lab` (serveur utilisé : celui de `resolv.conf`, donc le resolver `192.168.0.2`)
- **Output attendu** : `status: NOERROR`, flags `qr rd ra`, section ANSWER contenant `www.woodytoys.lab. IN A 192.168.0.4`.
- **Output obtenu** :

<img width="928" height="626" alt="image" src="https://github.com/user-attachments/assets/691573cb-97be-4364-8928-aa10d3ed4071" />


```
;; ->>HEADER<<- opcode: QUERY, status: REFUSED, id: 24589
;; flags: qr rd; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available
; EDE: 18 (Prohibited)
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
```

- **Analyse** :
  - Une réponse revient en 1 ms depuis `192.168.0.2#53` : la connectivité réseau et le service sont fonctionnels.
  - `status: REFUSED` : le serveur reçoit la requête mais refuse de la traiter.
  - Le flag `ra` (recursion available) est absent. dig avertit que la récursion a été demandée (`rd`) sans être accordée.
  - `EDE 18 (Prohibited)` : le code d'erreur étendu de BIND indique un refus dû à une **règle de contrôle d'accès**.

> **Conclusion** : le resolver refuse la récursion au client.

### 2.4 Wireshark : échange DNS client ↔ resolver

- **Lien** : resolver ↔ Switch
- **Filtre** : `dns`
- **Action déclenchée** : `dig www.woodytoys.lab` depuis direction
- **Output attendu** : une requête de direction vers `192.168.0.2`, une requête du resolver vers le soa `192.168.0.3` (zone en forward), la réponse du soa, puis la réponse `NOERROR` au client.
- **Output obtenu** :

<img width="1670" height="52" alt="image" src="https://github.com/user-attachments/assets/9b3de3e1-7ef5-4f43-ba0b-e216ca41e0a6" />

<img width="1418" height="266" alt="image" src="https://github.com/user-attachments/assets/74ca3588-b9b8-49f4-807f-591673a814aa" />


- **Analyse** : la capture ne contient que deux paquets : la requête de direction vers le resolver, puis la réponse immédiate du resolver. Dans cette réponse, les flags indiquent `Reply code: Refused (5)` et `Recursion available: 0`. **Aucune requête n'est transmise au soa.**

> **Conclusion** : le blocage se situe sur le resolver, avant toute tentative de résolution.

---

## 3. Identification et description du problème

### 3.1 Hypothèse

Synthèse des indices :

1. Les services DHCP et DNS sont démarrés et écoutent sur les bons ports et les bonnes interfaces (netstat).
2. Le client reçoit une configuration correcte, avec le resolver `192.168.0.2` comme serveur DNS (Wireshark DHCP).
3. Le resolver répond au client, ce qui montre que le réseau fonctionne. Mais il répond par un `REFUSED` sans récursion, avec le code `EDE 18 Prohibited` (dig).
4. Le resolver ne transmet aucune requête au soa (Wireshark DNS), et ses logs indiquent `denied`.

**Hypothèse** : la configuration de `named` sur le resolver contient une règle de contrôle d'accès (`allow-recursion`, `allow-query` ou une ACL associée) qui n'autorise pas le réseau des clients, `192.168.0.0/24`, à utiliser la récursion. Le resolver rejette donc toutes les requêtes du LAN avant même de les relayer vers le soa.

### 3.2 Vérification dans la configuration

Fichiers consultés sur le resolver : `/etc/bind/named.conf.options`, `/etc/bind/named.conf`, `/etc/bind/named.conf.local`.

- `named.conf.options` ne contient aucune restriction. Cependant, `named.conf` contient son propre bloc `options` et **n'inclut pas** `named.conf.options`. Ce dernier fichier n'est donc jamais chargé.
- Extrait pertinent de `/etc/bind/named.conf` :

```
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	listen-on { any; };
	listen-on-v6 { none; };
	...
	dnssec-validation no;
};

zone "woodytoys.lab" IN {
	type forward;
	forwarders{192.168.0.3;};
};
```

- `ip a` sur le resolver : `inet 192.168.0.2/24 scope global eth0`.

> **L'hypothèse est confirmée.** La récursion n'est autorisée que pour `192.168.1.0/24` et `127.0.0.1`, alors que le LAN est **`192.168.0.0/24`**. L'erreur porte sur le troisième octet. Aucun client du réseau n'a donc droit à la récursion.

*Remarque* : `named-checkconf` signale un avertissement sur la zone forward `0.168.192.in-addr.arpa`, qui hérite de `forward first`. Ce n'est pas bloquant, mais `forward only` correspond mieux à l'intention : interroger uniquement le soa pour les zones internes.

---

## 4. Proposition de solution

### 4.1 Correction

Dans `/etc/bind/named.conf` sur le resolver, remplacer `192.168.1.0/24` par `192.168.0.0/24` dans `allow-recursion` :

```
allow-recursion {
		192.168.0.0/24;
		127.0.0.1/32;
};
```

*Optionnel* : ajouter `forward only;` dans les zones `woodytoys.lab` et `0.168.192.in-addr.arpa`.

Ensuite :

1. `named-checkconf` pour vérifier la syntaxe ;
2. `rndc reload` (ou arrêt puis relance de `named`) pour appliquer la configuration.

---

## 5. Usage des IAGs

| Outil  | Usage                                                                                                      |
|--------|------------------------------------------------------------------------------------------------------------|
| Claude | Correction de l'orthographe et reformulation des analyses rédigées à partir de mes notes                    |
| Claude | Mise en page du rapport en Markdown pour GitHub (tableaux, blocs de code, sommaire, encadrés de conclusion) |

Les manipulations, les commandes, les captures, les outputs et le diagnostic ont été réalisés par moi sur le labo GNS3. L'IA n'a eu accès qu'au texte de mes notes : elle n'a exécuté aucune commande et n'a pas analysé directement le labo.