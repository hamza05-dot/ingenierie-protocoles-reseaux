# Module 6 : NAT pour IPv4

*Réseau, Sécurité et Automatisation d'entreprise v7.0 (ENSA) — Cisco*
*Auteur du support : Hanene BOUHADDA*

---

## Sommaire

1. [Caractéristiques de la NAT](#1-caractéristiques-de-la-nat)
2. [Types de NAT](#2-types-de-nat)
3. [NAT statique](#3-nat-statique)
4. [NAT dynamique](#4-nat-dynamique)
5. [PAT (surcharge NAT)](#5-pat-surcharge-nat)
6. [NAT64](#6-nat64)
7. [NAT Gateway (cloud)](#7-nat-gateway-cloud)
8. [VPN et tables de routage](#8-vpn-et-tables-de-routage)

---

## 1. Caractéristiques de la NAT

### 1.1 Espace d'adressage privé IPv4

- Les adresses IPv4 privées **ne peuvent pas être acheminées sur Internet**. Elles sont utilisées au sein d'une entreprise ou d'un site pour permettre aux périphériques de communiquer localement.
- Pour qu'un périphérique avec une adresse privée accède aux ressources en dehors du réseau local, l'adresse privée doit d'abord être **traduite en adresse publique**.
- La **NAT** (Network Address Translation) assure cette traduction.

| Classe | Plage d'adresses | Notation CIDR |
|:------:|------------------|---------------|
| A | 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| B | 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| C | 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

![Routeur NAT entre réseau interne privé et Internet public](images/slide03_23.png)

### 1.2 Qu'est-ce que la NAT ?

- L'utilisation principale de la NAT est de **limiter la consommation d'adresses IPv4 publiques**.
- Elle permet aux réseaux d'utiliser des adresses IPv4 privées en interne et les traduit en adresse publique lorsque nécessaire.
- Un routeur NAT fonctionne généralement à la **périphérie d'un réseau d'extrémité (stub)**.
- Quand un périphérique interne veut communiquer vers l'extérieur, le paquet est transmis au routeur périphérique, qui traduit l'adresse privée interne en adresse publique routable.

![Réseau stub avec routeur de bordure NAT (R2)](images/slide04_26.png)

### 1.3 Comment fonctionne la NAT

PC1 souhaite communiquer avec un serveur Web externe (209.165.201.1) :

1. PC1 envoie un paquet adressé au serveur Web.
2. R2 reçoit le paquet et lit l'adresse IPv4 source pour déterminer s'il faut une traduction.
3. R2 ajoute un mappage adresse locale → adresse globale dans la **table NAT**.
4. R2 envoie le paquet avec l'adresse source traduite vers la destination.
5. Le serveur répond à l'adresse globale interne de PC1 (209.165.200.226).
6. R2 consulte sa table NAT, retrouve l'entrée correspondante, traduit l'adresse globale interne (209.165.200.226) en adresse locale interne (192.168.10.10) et transfère le paquet vers PC1.

![Fonctionnement de la NAT et table NAT](images/slide05_29.png)

### 1.4 Terminologie NAT

| Terme | Définition | Exemple |
|-------|------------|---------|
| **Adresse locale interne** (inside local) | Adresse de la source vue du réseau interne, généralement privée | 192.168.10.10 (PC1) |
| **Adresse globale interne** (inside global) | Adresse de la source vue du réseau externe | 209.165.200.226 |
| **Adresse globale externe** (outside global) | Adresse de destination vue du réseau externe | 209.165.201.1 (serveur Web) |
| **Adresse locale externe** (outside local) | Adresse de destination vue du réseau interne. Rarement différente de l'adresse globale externe | 209.165.201.1 |

![Terminologie NAT : SA / DA avant et après traduction](images/slide06_32.png)

---

## 2. Types de NAT

### 2.1 NAT statique

Mappage **un à un** des adresses locales et globales, configuré par l'administrateur et constant.

- Utile pour les serveurs Web ou périphériques qui doivent avoir une adresse permanente accessible depuis Internet.
- Sert aussi aux périphériques qui doivent être accessibles à distance par le personnel autorisé, mais pas par tous les internautes.

> **Remarque :** la NAT statique nécessite suffisamment d'adresses publiques pour satisfaire le nombre total de sessions utilisateur simultanées.

![NAT statique : table de mappage](images/slide08_37.png)

### 2.2 NAT dynamique

Utilise un **pool d'adresses publiques** attribuées selon le principe **premier arrivé, premier servi**.

- Quand un périphérique interne demande l'accès à l'extérieur, une adresse publique disponible du pool lui est attribuée.
- Les autres adresses du pool restent disponibles.

> **Remarque :** comme pour la NAT statique, il faut suffisamment d'adresses publiques pour le nombre de sessions simultanées.

![NAT dynamique : pool d'adresses](images/slide09_40.png)

### 2.3 Traduction d'adresses de port (PAT)

La **PAT**, aussi appelée **NAT surcharge (overload)**, mappe plusieurs adresses IPv4 privées vers **une seule adresse publique** (ou quelques-unes).

- Le routeur utilise le **numéro de port source** pour identifier de manière unique chaque traduction.
- La PAT garantit que les périphériques utilisent un numéro de port TCP différent pour chaque session avec un serveur sur Internet.

![Table NAT avec surcharge (PAT)](images/slide10_43.png)

### 2.4 Port disponible suivant

La PAT tente de **conserver le port source d'origine**. Si celui-ci est déjà utilisé, elle attribue le premier port disponible dans le groupe de ports approprié : **0–511**, **512–1023** ou **1024–65535**.

- S'il n'y a plus de ports disponibles et que le pool contient plusieurs adresses, la PAT passe à l'adresse suivante pour essayer d'attribuer le port d'origine.
- Le processus continue jusqu'à épuisement des ports et des adresses du pool.

![Port disponible suivant](images/slide11_51.png)

### 2.5 Rappel : la couche transport et les numéros de port

- Les adresses IP désignent les **machines** ; plusieurs applications tournent sur une machine.
- Les **numéros de port** identifient les processus applicatifs communicants (TCP et UDP).

![Adressage de ports](images/slide12_69.png)

| Plage | Groupe de ports |
|-------|-----------------|
| 0 – 1023 | Ports réservés (services connus) |
| 1024 – 49151 | Ports inscrits |
| 49152 – 65535 | Ports dynamiques et/ou privés |

![Ports réservés TCP / UDP](images/slide13_72.png)

![Numéros de port](images/slide13_73.png)

- **Ports réservés :** numéros réservés à des services et applications connus (ex. 21 FTP, 23 Telnet, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS).
- **Ports inscrits :** affectés à des processus ou applications particulières d'utilisateurs ; aussi utilisés par des processus client.
- **Ports privés ou dynamiques :** affectés dynamiquement aux applications clientes lorsqu'une connexion à un service est initiée.

![Ports inscrits et dynamiques](images/slide14_76.png)

### 2.6 Comparaison NAT / PAT

| NAT | PAT |
|-----|-----|
| Mappage **un-à-un** entre une adresse locale interne et une adresse globale interne | Une adresse globale interne peut être mappée à **de nombreuses** adresses locales internes |
| Utilise uniquement les **adresses IPv4** pour la traduction | Utilise les **adresses IPv4 et les ports source TCP/UDP** |
| Une adresse globale interne unique est requise **pour chaque hôte** interne accédant à l'extérieur | Une seule adresse globale interne peut être **partagée** par plusieurs hôtes |

Exemple :

- NAT : `209.165.200.226` ⇄ `192.168.10.10`
- PAT : `209.165.200.226:2031` ⇄ `192.168.10.10:2031`

### 2.7 Paquets sans segment de couche 4

Certains paquets, comme les messages **ICMPv4**, ne contiennent pas de numéro de port de couche 4. Les requêtes d'écho et réponses d'écho ICMPv4 incluent un **ID de requête**, utilisé pour associer une demande à sa réponse. Les autres messages ICMPv4 et protocoles sans ports TCP/UDP sont traités différemment et sortent du cadre du cours.

### 2.8 Inconvénients de la NAT

- La NAT augmente les délais de transfert.
- L'adressage de bout en bout est perdu.
- Perte de la traçabilité IP de bout en bout.
- Elle complique l'utilisation de protocoles de tunneling comme **IPsec**.
- Les services nécessitant des connexions TCP initiées depuis l'extérieur, ou les protocoles sans état (UDP), peuvent être perturbés.

---

## 3. NAT statique

### 3.1 Scénario

- Mappage **un à un** entre une adresse interne et une adresse externe.
- Permet à des périphériques externes d'établir des connexions vers des périphériques internes via l'adresse publique attribuée statiquement.
- Exemple : un serveur Web interne mappé à une adresse globale interne spécifique pour être accessible depuis l'extérieur.

![Scénario de NAT statique](images/slide19_92.png)

### 3.2 Configuration

Deux étapes :

1. Créer le mappage adresse locale interne → adresse globale interne avec `ip nat inside source static`.
2. Désigner les interfaces **inside** / **outside** avec `ip nat inside` et `ip nat outside`.

```
R2(config)# ip nat inside source static 192.168.10.254 209.165.201.5
R2(config)#
R2(config)# interface serial 0/1/0
R2(config-if)# ip address 192.168.1.2 255.255.255.252
R2(config-if)# ip nat inside
R2(config-if)# exit
R2(config)# interface serial 0/1/1
R2(config-if)# ip address 209.165.200.1 255.255.255.252
R2(config-if)# ip nat outside
```

### 3.3 Analyse du processus

1. Le client envoie un paquet au serveur Web (destination 209.165.201.5).
2. R2 reçoit le paquet sur son interface NAT externe et consulte sa table NAT.
3. R2 traduit l'adresse globale interne en adresse locale interne (192.168.10.254) et transfère le paquet.
4. Le serveur Web répond avec son adresse locale interne.
5. R2 reçoit la réponse sur son interface NAT interne et traduit l'adresse source en adresse globale interne.

![Analyse de la NAT statique](images/slide21_101.png)

### 3.4 Vérification

```
R2# show ip nat translations
Pro Inside global  Inside local    Outside local  Outside global
--- 209.165.201.5  192.168.10.254  ---            ---
Total number of translations: 1
```

Pendant une session active :

```
R2# show ip nat translations
Pro Inside global  Inside local    Outside local    Outside global
tcp 209.165.201.5  192.168.10.254  209.165.200.254  209.165.200.254
--- 209.165.201.5  192.168.10.254  ---              ---
Total number of translations: 2
```

La traduction statique est **toujours présente** dans la table, qu'il y ait ou non du trafic.

```
R2# show ip nat statistics
Total active translations: 1 (1 static, 0 dynamic; 0 extended)
Outside interfaces:
  Serial0/1/1
Inside interfaces:
  Serial0/1/0
Hits: 4  Misses: 1
(output omitted)
```

> Astuce : pour tester proprement, exécuter `clear ip nat statistics` avant le test.

---

## 4. NAT dynamique

### 4.1 Scénario

- Mappe **automatiquement** les adresses locales internes aux adresses globales internes.
- Utilise un **pool** d'adresses globales internes, disponible pour tous les hôtes (premier arrivé, premier servi).
- Si toutes les adresses du pool sont utilisées, le périphérique suivant doit **attendre** qu'une adresse se libère.

![Scénario de NAT dynamique](images/slide25_110.png)

### 4.2 Configuration (5 étapes)

1. Définir le pool d'adresses : `ip nat pool`.
2. Créer une ACL standard qui autorise uniquement les adresses à traduire.
3. Lier l'ACL au pool : `ip nat inside source list`.
4. Identifier les interfaces **inside**.
5. Identifier les interfaces **outside**.

```
R2(config)# ip nat pool NAT-POOL1 209.165.200.226 209.165.200.240 netmask 255.255.255.224
R2(config)# access-list 1 permit 192.168.0.0 0.0.255.255
R2(config)# ip nat inside source list 1 pool NAT-POOL1
R2(config)# interface serial 0/1/0
R2(config-if)# ip nat inside
R2(config-if)# interface serial 0/1/1
R2(config-if)# ip nat outside
```

### 4.3 Analyse : de l'intérieur vers l'extérieur

1. PC1 et PC2 envoient des paquets demandant une connexion au serveur.
2. R2 reçoit le premier paquet de PC1, vérifie l'ACL, sélectionne une adresse globale disponible et crée une entrée dans la table NAT.
3. R2 remplace l'adresse source 192.168.10.10 par 209.165.200.226 et transmet le paquet. PC2 suit le même processus avec 209.165.200.227.

![NAT dynamique : intérieur vers extérieur](images/slide28_117.png)

### 4.4 Analyse : de l'extérieur vers l'intérieur

4. Le serveur répond à 209.165.200.226 (PC1) et 209.165.200.227 (PC2).
5. R2 consulte sa table NAT et traduit les adresses de destination vers 192.168.10.10 (PC1) et 192.168.11.10 (PC2).
6. PC1 et PC2 reçoivent les paquets et poursuivent la conversation. Le routeur répète les étapes 2 à 5 pour chaque paquet.

![NAT dynamique : extérieur vers intérieur](images/slide29_120.png)

### 4.5 Vérification

```
R2# show ip nat translations
Pro Inside global     Inside local   Outside local  Outside global
--- 209.165.200.228   192.168.10.10  ---            ---
--- 209.165.200.229   192.168.11.10  ---            ---
```

Avec le mot-clé `verbose`, on obtient en plus la date de création et la durée d'utilisation de chaque entrée :

```
R2# show ip nat translation verbose
Pro Inside global     Inside local   Outside local  Outside global
tcp 209.165.200.228   192.168.10.10  ---            ---
    create 00:02:11, use 00:02:11 timeout:86400000, left 23:57:48, ...
```

Par défaut, les entrées expirent après **24 heures**, sauf configuration de `ip nat translation timeout timeout-seconds`. Pour effacer les entrées dynamiques avant expiration :

| Commande | Description |
|----------|-------------|
| `clear ip nat translation *` | Efface toutes les entrées dynamiques de la table NAT |
| `clear ip nat translation inside global-ip local-ip [outside local-ip global-ip]` | Efface une entrée dynamique simple (interne, ou interne + externe) |
| `clear ip nat translation protocol inside global-ip global-port local-ip local-port [outside local-ip local-port global-ip global-port]` | Efface une entrée dynamique étendue |

```
R2# show ip nat statistics
Total active translations: 4 (0 static, 4 dynamic; 0 extended)
Peak translations: 4, occurred 00:31:43 ago
Outside interfaces:
  Serial0/1/1
Inside interfaces:
  Serial0/1/0
Hits: 47  Misses: 0
CEF Translated packets: 47, CEF Punted packets: 0
Expired translations: 5
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 1 pool NAT-POOL1 refcount 4
 pool NAT-POOL1: netmask 255.255.255.224
   start 209.165.200.226 fin 209.165.200.240
   type generic, total addresses 15, allocated 2 (13%), misses 0
(output omitted)
```

On peut aussi filtrer la configuration :

```
R2# show running-config | include NAT
ip nat pool NAT-POOL1 209.165.200.226 209.165.200.240 netmask 255.255.255.224
ip nat inside source list 1 pool NAT-POOL1
```

---

## 5. PAT (surcharge NAT)

### 5.1 PAT avec une seule adresse IPv4

Ajouter le mot-clé `overload` à la commande `ip nat inside source`. Ici, tous les hôtes du réseau 192.168.0.0/16 (ACL 1) sont traduits vers l'adresse IPv4 de l'interface de sortie (209.165.200.225). Les flux sont distingués par les **numéros de port** dans la table NAT.

```
R2(config)# ip nat inside source list 1 interface serial 0/1/0 overload
R2(config)# access-list 1 permit 192.168.0.0 0.0.255.255
R2(config)# interface serial0/1/0
R2(config-if)# ip nat inside
R2(config-if)# exit
R2(config)# interface Serial0/1/1
R2(config-if)# ip nat outside
```

> ⚠️ **Note :** dans le support de cours, la première commande référence `serial 0/1/0` (interface *inside*). Pour traduire vers l'adresse de l'interface publique (209.165.200.225, S0/1/1), la commande doit normalement référencer l'interface **outside** : `ip nat inside source list 1 interface serial 0/1/1 overload`.

### 5.2 PAT avec un pool d'adresses

Un FAI peut allouer plusieurs adresses publiques. On ajoute simplement `overload` à la commande liant l'ACL au pool :

```
R2(config)# ip nat pool NAT-POOL2 209.165.200.226 209.165.200.240 netmask 255.255.255.224
R2(config)# access-list 1 permit 192.168.0.0 0.0.255.255
R2(config)# ip nat inside source list 1 pool NAT-POOL2 overload
R2(config)# interface serial0/1/0
R2(config-if)# ip nat inside
R2(config-if)# interface serial0/1/1
R2(config-if)# ip nat outside
```

> ⚠️ **Note :** le support original répète `serial0/1/0` pour la commande `ip nat outside` ; l'interface *outside* est bien `serial0/1/1` (corrigé ci-dessus).

### 5.3 Analyse : PC vers serveur

1. PC1 et PC2 envoient des paquets à Svr1 et Svr2.
2. Le paquet de PC1 atteint R2 en premier : l'adresse source devient 209.165.200.225 (adresse globale interne) puis le paquet part vers Svr1.
3. Le paquet de PC2 arrive : l'adresse source devient aussi 209.165.200.225. PC2 a le même port source qu'une entrée existante (celle de PC1) ; la PAT **incrémente le port source** jusqu'à obtenir une valeur unique dans sa table : **1445**.

![Analyse PAT : PC vers serveur](images/slide39_150.png)

### 5.4 Analyse : serveur vers PC

1. Les serveurs utilisent le port source du paquet reçu comme port de destination, et l'adresse source comme adresse de destination, pour le trafic de retour.
2. R2 change l'adresse de destination du paquet de Svr1 (209.165.200.225 → 192.168.10.10) et le transfère à PC1.
3. R2 change l'adresse de destination du paquet de Svr2 (209.165.200.225 → 192.168.10.11) et rétablit le port de destination d'origine (**1444**), puis transfère à PC2.

![Analyse PAT : serveur vers PC](images/slide41_155.png)

### 5.5 Vérification

Les mêmes commandes que pour la NAT statique et dynamique sont utilisées. Deux hôtes internes différents partagent la **même** adresse globale interne ; ce sont les **numéros de port** qui distinguent les deux sessions.

```
R2# show ip nat translations
Pro Inside global          Inside local         Outside local        Outside global
tcp 209.165.200.225:1444   192.168.10.10:1444   209.165.201.1:80     209.165.201.1:80
tcp 209.165.200.225:1445   192.168.11.10:1444   209.165.202.129:80   209.165.202.129:80
```

```
R2# show ip nat statistics
Total active translations: 4 (0 static, 2 dynamic; 2 extended)
Peak translations: 2, occurred 00:31:43 ago
Outside interfaces:
  Serial0/1/1
Inside interfaces:
  Serial0/1/0
Hits: 4  Misses: 0
CEF Translated packets: 47, CEF Punted packets: 0
Expired translations: 0
Dynamic mappings:
-- Inside Source
[Id: 3] access-list 1 pool NAT-POOL2 refcount 2
 pool NAT-POOL2: netmask 255.255.255.224
   start 209.165.200.225 end 209.165.200.240
   type generic, total addresses 15, allocated 1 (6%), misses 0
(output omitted)
```

---

## 6. NAT64

### 6.1 NAT pour IPv6 ?

IPv6 a été conçu pour rendre la NAT IPv4 inutile. Cependant :

- IPv6 possède son propre espace privé : les **adresses locales uniques (ULA)**, similaires aux adresses privées RFC 1918 d'IPv4 mais avec un objectif différent.
- Les ULA sont destinées uniquement aux communications locales au sein d'un site ; elles ne sont pas faites pour fournir de l'espace d'adressage supplémentaire ni un niveau de sécurité.
- IPv6 permet la traduction de protocole entre IPv4 et IPv6 : **NAT64**.

### 6.2 Transition IPv4 / IPv6

**Adresse IPv4 compatible** : `::a.b.c.d`

- Utilisée par les machines supportant les deux plans d'adressage (**dual stack**, ou double pile).
- Commence par 96 zéros suivis d'une adresse IPv4.

![Adresse IPv4 compatible](images/slide46_180.png)

**Adresse IPv4 mappée** : `::FFFF:a.b.c.d`

- Utilisée par les machines qui ne supportent que IPv4 pour communiquer dans un réseau à espace d'adressage IPv6.
- Commence par 80 zéros suivis de 16 bits à 1 (`FFFF` en hexadécimal) puis de l'adresse IPv4.

![Adresse IPv4 mappée](images/slide46_182.png)

### 6.3 NAT64

- La NAT pour IPv6 est utilisée dans un contexte très différent de la NAT IPv4.
- Elle fournit de façon transparente un accès entre réseaux **IPv6 uniquement** et réseaux **IPv4 uniquement**. Elle ne sert **pas** à traduire des adresses IPv6 privées en adresses IPv6 globales.
- Ce n'est **pas** une stratégie à long terme, mais un mécanisme **temporaire** d'aide à la migration d'IPv4 vers IPv6.

![NAT64 : flux de trafic traduit et natif](images/slide47_186.png)

---

## 7. NAT Gateway (cloud)

Un **NAT Gateway** est un composant réseau essentiel dans le cloud (AWS, GCP, Azure) qui permet aux ressources d'un **sous-réseau privé** de communiquer avec Internet tout en restant **invisibles depuis l'extérieur**.

- Permet aux instances d'un sous-réseau privé de se connecter à des services en dehors du VPC (Virtual Private Cloud), tout en empêchant les services externes d'initier une connexion vers ces instances.
- Conçu pour du trafic IPv4, ou IPv6 (via DNS64 et NAT64).

![NAT Gateway dans un VPC](images/slide49_191.png)

### 7.1 Types de connectivité

**Publique (par défaut)**

- Les instances des sous-réseaux privés se connectent à Internet via la passerelle NAT publique, sans pouvoir recevoir de connexions entrantes non sollicitées.
- Elle est créée dans un **sous-réseau public** et associée à une **adresse IP élastique (Elastic IP)**.
- Le trafic est acheminé vers l'**Internet Gateway** du VPC.
- Peut aussi servir à se connecter à d'autres VPC, via une passerelle de transit (*transit gateway*) ou une passerelle privée virtuelle (*virtual private gateway*).

**Privée**

- Les instances des sous-réseaux privés se connectent à d'autres VPC ou au réseau sur site, sans connexions entrantes non sollicitées.
- Le trafic passe par une passerelle de transit ou une passerelle privée virtuelle.
- On **ne peut pas** associer d'adresse IP élastique à une passerelle NAT privée.
- Si le trafic d'une NAT privée est acheminé vers l'Internet Gateway, celle-ci le **rejette**.

### 7.2 Accès à Internet depuis un sous-réseau privé

Si les instances du sous-réseau privé de la zone de disponibilité A doivent accéder à Internet, il faut créer une route vers la passerelle NAT de la zone B. Pour améliorer la **résilience**, on peut créer une passerelle NAT dans **chaque** zone de disponibilité contenant des ressources nécessitant un accès à Internet.

![Accès Internet depuis un sous-réseau privé](images/slide52_205.png)

### 7.3 Rôles du NAT Gateway

- **Accès sortant pour le réseau privé :** mises à jour, packages de dépendances, appels d'API externes.
- **Blocage des connexions entrantes (sécurité) :** Internet ne peut pas initier de connexion directe ; les machines restent masquées derrière l'IP du NAT Gateway.
- **Traduction d'adresses (SNAT) :** remplace l'IP privée source par l'IP publique fixe, puis redirige la réponse vers la bonne instance.

### 7.4 NAT Gateway vs Internet Gateway

- **Internet Gateway :** communication **bidirectionnelle** (entrante et sortante) pour un sous-réseau **public**.
- **NAT Gateway :** communication **unidirectionnelle (sortante)** pour un sous-réseau **privé**.

![NAT Gateway vs Internet Gateway](images/slide54_210.png)

---

## 8. VPN et tables de routage

- Les notions de **VPN** (Virtual Private Network) et de **tables de routage** sont très liées.
- Quand un tunnel VPN est établi, le système d'exploitation ou le routeur modifie sa table de routage pour diriger le trafic spécifique à travers l'interface virtuelle sécurisée (le tunnel) plutôt que par la connexion Internet standard.

![VPN et route tables](images/slide56_215.png)

### 8.1 La passerelle VPN

La passerelle VPN aide à créer des connexions chiffrées intersites (depuis des emplacements locaux vers le réseau virtuel) ou entre réseaux virtuels. Configurations possibles :

- **VPN site à site :** connecte un réseau local (siège, data center) à un réseau virtuel via une liaison IPsec/IKE permanente.
- **VPN point à site :** permet à des ordinateurs ou appareils nomades de se connecter de manière sécurisée au réseau virtuel de l'entreprise.
- **VPN réseau virtuel à réseau virtuel :** relie directement deux réseaux virtuels (par exemple entre deux régions d'un même fournisseur cloud) en faisant transiter le trafic chiffré sur le réseau de l'opérateur.

![Plusieurs connexions VPN site à site au même réseau virtuel](images/slide57_219.png)

### 8.2 Comment la table de routage interagit avec un VPN

Quand un tunnel VPN s'établit (sur un poste client, un routeur ou un pare-feu), le système VPN ajoute ou modifie des **routes**. Une entrée de table de routage contient principalement :

- **Destination IP / Subnet :** l'adresse réseau visée.
- **Gateway / Next Hop :** l'adresse où envoyer les paquets.
- **Interface :** physique (eth0, wlan0) ou virtuelle (tun0, ppp0, WireGuard).
- **Metric :** priorité de la route (valeur plus faible = priorité plus élevée).

![Table de routage : route via VPN vs route locale/Internet](images/slide58_222.png)

### 8.3 Comment le VPN modifie la table de routage

- **Route par défaut (0.0.0.0/0) :**
  - *Full tunnel :* le VPN modifie la passerelle par défaut ; tout le trafic Internet est encapsulé vers le serveur VPN.
  - *Split tunneling :* seuls les flux destinés au réseau de l'entreprise (ex. 192.168.1.0/24) passent par le VPN ; le reste utilise le FAI.
- **Interface virtuelle :** à la connexion, une interface (tun0, tap0, ppp0…) est créée avec sa propre adresse IP ; la table associe les réseaux distants à cette interface.
- **Next hop :** pour joindre le réseau distant, le prochain saut est l'IP de la passerelle VPN à l'intérieur du tunnel.

### 8.4 Full tunneling vs Split tunneling

| Critère | Full Tunneling (tunnel complet) | Split Tunneling (tunnel fractionné) |
|---------|----------------------------------|--------------------------------------|
| **Principe** | **Tout** le trafic passe par le VPN | **Seul** le trafic professionnel/spécifique passe par le VPN |
| **Table de routage** | Modifie la route par défaut (`0.0.0.0/0`) pour pointer vers l'interface VPN (`tun0`) | Conserve la route par défaut vers la box/FAI, ajoute des routes spécifiques (ex. `10.0.0.0/8`, `192.168.1.0/24`) |
| **Avantages** | Sécurité maximale, masquage total de l'IP sur Internet | Moins de consommation de bande passante VPN, accès rapide aux équipements locaux (imprimantes, NAS) |
| **Cas d'usage** | VPN commercial (Wi-Fi public), accès d'entreprise à sécurité renforcée | Télétravail quotidien (navigation personnelle + accès au réseau d'entreprise) |

![Full vs Split tunneling (aperçu du support)](images/slide60_227.png)

### 8.5 Problèmes fréquents liés au routage VPN

- **Conflit d'adressage IP (subnet overlap) :** si le réseau local domestique et celui de l'entreprise utilisent le même sous-réseau (ex. 192.168.1.0/24), la table de routage ne peut pas distinguer l'imprimante locale du serveur d'entreprise.
- **Fuites DNS (DNS leak) :** les requêtes IP passent par le VPN, mais les résolutions DNS utilisent toujours le serveur DNS du FAI faute de route DNS dédiée.
- **Problèmes de métrique :** si la route par défaut du VPN n'a pas une métrique assez faible, le trafic Internet continue de sortir par l'interface Wi-Fi/Ethernet physique.

---

## Annexe : commandes NAT à retenir

| Objectif | Commande |
|----------|----------|
| NAT statique | `ip nat inside source static <local> <global>` |
| Définir un pool | `ip nat pool <nom> <début> <fin> netmask <masque>` |
| Lier ACL et pool (NAT dynamique) | `ip nat inside source list <n°> pool <nom>` |
| PAT sur une interface | `ip nat inside source list <n°> interface <interface> overload` |
| PAT sur un pool | `ip nat inside source list <n°> pool <nom> overload` |
| Interface interne / externe | `ip nat inside` / `ip nat outside` |
| Voir les traductions | `show ip nat translations` (`verbose` pour le détail) |
| Voir les statistiques | `show ip nat statistics` |
| Effacer les traductions | `clear ip nat translation *` |
| Effacer les statistiques | `clear ip nat statistics` |
| Modifier le délai d'expiration | `ip nat translation timeout <secondes>` |

---

*Document généré à partir de « NAT.pdf » (Module 6 : NAT pour IPv4, Cisco ENSA v7.0).*
