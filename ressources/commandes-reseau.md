# Commandes réseau

Fiche de référence des commandes rencontrées dans le cours **Ingénierie des Protocoles Réseaux**.
Seules les commandes étudiées ensemble sont ajoutées.

Légende : **[Cours]** = vient des slides de la professeure ; **[Ajout]** = explication complémentaire, absente des slides.

## Sommaire

- **Guides par tâche** : [`guide-ospf.md`](guide-ospf.md) · [`guide-bgp.md`](guide-bgp.md)
- [Notions générales IOS](#notions-générales-ios)
  - [Les modes](#1-les-modes--le-prompt-dit-où-vous-êtes) · [Navigation](#2-se-déplacer-et-se-faciliter-la-vie) · [Interfaces](#3-les-interfaces--choisir-configurer-allumer) · [Liens série](#4-les-liens-série--dce-et-dte) · [Interfaces virtuelles](#5-les-interfaces-virtuelles) · [Adresses et masques](#6-adresses-et-masques-à-connaître) · [Routes statiques](#7-les-routes-statiques) · [Quelle commande show](#8-quelle-commande-show-pour-quelle-question-) · [Sauvegarder](#9-sauvegarder-et-effacer)
- [Routage (IOS Cisco)](#routage-ios-cisco)
  - [show ip route](#show-ip-route)
- [OSPF (IOS Cisco)](#ospf-ios-cisco)
  - [show ip protocols](#show-ip-protocols)
  - [show ip ospf neighbor](#show-ip-ospf-neighbor)
  - [show ip ospf database](#show-ip-ospf-database)
  - [router-id](#router-id)

---

## Notions générales IOS

Ce qu'il faut comprendre **avant** les commandes de chaque protocole. Les guides par tâche : [`guide-ospf.md`](guide-ospf.md) et [`guide-bgp.md`](guide-bgp.md).

### 1. Les modes : le prompt dit où vous êtes

| Prompt | Mode | Comment y aller | À quoi il sert |
|---|---|---|---|
| `R1>` | **User EXEC** | Connexion | Presque rien |
| `R1#` | **Privileged EXEC** | `enable` | Les commandes `show`, `ping`, `copy`, `clear` |
| `R1(config)#` | **Configuration globale** | `configure terminal` (ou `conf t`) | Nom du routeur, routes statiques, création de processus et d'interfaces virtuelles |
| `R1(config-if)#` | **Configuration d'interface** | `interface <nom>` | Tout ce qui concerne **un port** : IP, `no shutdown`, `clock rate` |
| `R1(config-router)#` | **Configuration de protocole** | `router ospf 10`, `router bgp 65000` | Réglages du **protocole** : `network`, `neighbor`, `router-id` |
| `R1(config-line)#` | **Configuration de ligne** [Ajout] | `line console 0`, `line vty 0 4` | Accès console et distant |

**Règle simple** : une commande a **un seul bon mode**. Si elle est refusée (`% Invalid input detected` avec un `^`), regardez **le prompt** : vous êtes probablement dans le mauvais mode.

### 2. Se déplacer et se faciliter la vie

| Commande / touche | Effet |
|---|---|
| `exit` | Remonte **d'un niveau** (`config-if` vers `config`) |
| `end` ou `Ctrl+Z` | Revient **directement** au mode `#` depuis n'importe quel niveau |
| `no <commande>` | **Annule** une commande (`no shutdown`, `no ip domain-lookup`, `no router bgp 65000`...) |
| `?` | Aide : liste ce qu'on peut taper à cet endroit (`ip ?`, `router ?`) |
| **Tab** | Complète la commande |
| Abréviations | `conf t`, `int g0/0`, `sh ip int br`, `en` : IOS accepte tout ce qui est **sans ambiguïté** |
| `do <commande>` | Lance un `show` **sans quitter** le mode de configuration (`do show ip interface brief`) |
| `show running-config \| section ospf` | N'affiche que les lignes qui concernent `ospf`. Autres filtres : `\| include`, `\| begin` |
| `hostname R1` (global) | Change le **nom** du routeur (pas l'étiquette de Packet Tracer) |
| `no ip domain-lookup` (global) | Empêche un mot mal tapé d'être pris pour un nom DNS (longue attente) |

### 3. Les interfaces : choisir, configurer, allumer

**Nommer une interface** : *type + numéro*, par exemple `GigabitEthernet0/0`, `FastEthernet0/1`, `Serial0/0/0`. Les formes courtes marchent : `g0/0`, `s0/0/0`. Les numéros dépendent du modèle de routeur et des **modules** installés (un module série ajoute `Serial0/0/0` et `Serial0/0/1`).

**Séquence habituelle**

```text
R1(config)# interface Serial0/0/0               ! 1. entrer dans l'interface
R1(config-if)# ip address 198.133.219.1 255.255.255.248   ! 2. adresse + masque
R1(config-if)# no shutdown                      ! 3. allumer
R1(config-if)# exit
```

| Commande | Effet | Remarque |
|---|---|---|
| `interface <nom>` | Entre dans le mode de **cet** interface | Le prompt devient `(config-if)#` |
| `ip address <ip> <masque>` | Donne l'adresse | La retaper **remplace** l'ancienne adresse (pas de doublon) |
| `no shutdown` | **Allume** l'interface | **Par défaut les interfaces d'un routeur sont éteintes** (`administratively down`) |
| `shutdown` | Éteint l'interface | Utile pour simuler une panne |
| `description LIEN-VERS-FAI` [Ajout] | Ajoute un commentaire | N'a aucun effet sur le trafic |
| `interface range g0/0 - 1` [Ajout] | Configure **plusieurs interfaces d'un coup** | Utile surtout sur un switch |

**Lire l'état avec `show ip interface brief`**

| Status | Protocol | Signification | Quoi faire |
|---|---|---|---|
| `administratively down` | `down` | Interface **éteinte** par configuration | `no shutdown` |
| `down` | `down` | Allumée, mais **pas de signal** : câble absent ou mauvais port, **autre extrémité éteinte ou non configurée** | Vérifier le câble, configurer l'autre routeur |
| `up` | `down` | Signal présent mais le **protocole de liaison** ne fonctionne pas (encapsulation, DCE/DTE, horloge) | `show controllers`, `clock rate` |
| `up` | `up` | **Fonctionne** | — |

*Status* = couche 1 (physique) ; *Protocol* = couche 2 (liaison).

### 4. Les liens série : DCE et DTE

Un lien série a besoin d'**une horloge**. L'extrémité **DCE** la fournit avec `clock rate`, l'extrémité **DTE** la suit.

| Commande | Effet |
|---|---|
| `clock rate 128000` | Fixe la vitesse du lien (128 kbit/s). **Seulement sur le côté DCE** |
| `show controllers Serial0/0/1` | Indique si le port est **DCE** ou **DTE** |

**Remarques**

- Sur le côté **DTE**, `clock rate` répond `This command applies only to DCE interfaces` : c'est **normal**, ignorez-le.
- Dans Packet Tracer, avec un câble **Serial DCE**, l'équipement sur lequel vous **cliquez en premier** reçoit le côté **DCE**.
- Un lien série ne monte (`up/up`) que si **les deux extrémités sont allumées**.

### 5. Les interfaces virtuelles

Ce sont des interfaces **logicielles** : elles n'ont pas de câble.

| Type | Création | Usage | Remarque |
|---|---|---|---|
| **Loopback** | `interface loopback 0` puis `ip address 10.10.10.10 255.255.255.255` | Simuler un réseau (un serveur, « Internet »), router ID stable, session iBGP | **Toujours `up`**. On utilise un masque **/32**. Ne nécessite pas de `no shutdown` |
| **Sous-interface** [Ajout] | `interface g0/0.10` puis `encapsulation dot1Q 10` et `ip address ...` | Un **seul port physique** pour **plusieurs VLAN** (*router-on-a-stick*) | Le port physique doit être **allumé** (`no shutdown`) |
| **SVI** (interface VLAN) [Ajout] | `interface vlan 10` puis `ip address ...` | Adresse IP d'un **VLAN sur un switch** de niveau 3 | N'est `up` que si le VLAN existe et a un port actif |
| **Null0** | existe déjà | **Poubelle** : les paquets envoyés dedans sont jetés | Sert à créer une route (par exemple `ip route 0.0.0.0 0.0.0.0 Null0` chez le FAI) |

### 6. Adresses et masques à connaître

| Préfixe | Masque | Adresses | Machines utilisables | Usage typique |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 | LAN |
| /27 | 255.255.255.224 | 32 | 30 | Petit LAN |
| /28 | 255.255.255.240 | 16 | 14 | |
| /29 | 255.255.255.248 | 8 | 6 | |
| /30 | 255.255.255.252 | 4 | **2** | **Lien entre deux routeurs** |
| /32 | 255.255.255.255 | 1 | 1 | **Loopback**, une seule machine |

- **Machines utilisables = 2^(bits d'hôte) − 2** (on retire l'adresse de réseau et l'adresse de diffusion).
- Deux interfaces ne se parlent **directement** que si elles sont dans le **même sous-réseau**.
- **Wildcard** (OSPF) = 255.255.255.255 **moins** le masque.

### 7. Les routes statiques

```text
R1(config)# ip route <réseau> <masque> <next-hop IP  |  interface de sortie>
```

**3 façons d'indiquer la sortie**

| Façon | Exemple | Quand |
|---|---|---|
| **IP du prochain routeur** (*next hop*) | `ip route 192.168.3.0 255.255.255.0 192.168.2.2` | La plus **précise**. À préférer sur **Ethernet** |
| **Interface de sortie** | `ip route 0.0.0.0 0.0.0.0 Serial0/0/0` | Lien **série point-à-point** (un seul voisin possible) |
| Les deux | `ip route 0.0.0.0 0.0.0.0 Serial0/0/0 192.168.2.2` | Quand on veut être explicite |

**La route par défaut** : `ip route 0.0.0.0 0.0.0.0 ...`
- `0.0.0.0 0.0.0.0` correspond à **toute destination**. Elle ne s'utilise que s'**aucune route plus précise** n'existe. Notée **`S*`** dans `show ip route`.
- C'est la solution quand un réseau n'a **qu'une seule sortie** (un seul FAI) : **pas besoin de protocole de routage**.

**Remarques**

- La route par défaut vers `Null0` ne transmet rien : elle sert à **faire exister** `0.0.0.0/0` (voir guide BGP).
- **Distance administrative** [Ajout] (plus basse = préférée) : connecté **0**, statique **1**, eBGP **20**, OSPF **110**, iBGP **200**. Une route statique avec une distance **plus haute** (`ip route ... 200`) sert de **secours** (*floating static*).
- Le routeur choisit toujours la route avec le **préfixe le plus long** (la plus précise).
- Une route statique n'apparaît dans la table que si **son interface de sortie ou son next hop est joignable**.

**Vérifier** : `show ip route` (voir plus bas).

### 8. Quelle commande `show` pour quelle question ?

| Question | Commande |
|---|---|
| L'interface est-elle allumée ? Quelle IP ? | `show ip interface brief` |
| Le port est-il DCE ou DTE ? | `show controllers Serial0/0/1` |
| Quelles routes le routeur connaît-il ? | `show ip route` |
| Quels protocoles tournent, avec quels réseaux ? | `show ip protocols` |
| Qui sont mes voisins OSPF ? | `show ip ospf neighbor` |
| Qui sont mes voisins BGP, et quelle est leur état ? | `show ip bgp summary` |
| Quelles routes BGP connaît-il ? | `show ip bgp` |
| Qu'ai-je configuré ? | `show running-config` |
| Qu'est-ce qui sera rechargé au démarrage ? | `show startup-config` |
| Puis-je joindre cette machine ? | `ping <ip>` |
| Par quels routeurs passe-t-on ? | `traceroute <ip>` |

**Lire un `ping`**

| Symbole | Signification |
|---|---|
| `!` | Réponse reçue |
| `.` | Délai dépassé (pas de réponse) |
| `U` | Destination inaccessible |

`Success rate is 100 percent (5/5)` = les 5 paquets sont revenus. Le premier `.` suivi de `!!!!` est courant (résolution de l'adresse).

### 9. Sauvegarder et effacer

| Commande | Effet |
|---|---|
| `copy running-config startup-config` | **Sauvegarde** la configuration (la **running-config** est en RAM, **perdue au redémarrage** ; la **startup-config** est en NVRAM). Appuyer sur **Entrée** à la question du nom de fichier |
| `write memory` [Ajout] | Même effet, forme courte |
| `show running-config` / `show startup-config` | Comparer ce qui tourne et ce qui est sauvegardé |
| `erase startup-config` puis `reload` [Ajout] | Repartir d'un routeur **vide** |

**Au démarrage d'un routeur vide** : IOS propose le *initial configuration dialog*. Répondez **`no`** (ou `Ctrl+C`) : on configure à la main.

---

## Routage (IOS Cisco)

### show ip route

**Syntaxe**

```
R1# show ip route
```

`R1#` est l'invite du routeur en **mode privilégié** (le `#` l'indique). On tape seulement `show ip route`.

**Rôle** [Cours] : afficher le contenu de la **table de routage** du routeur (*Routing Table*).

**Ce que contient la table** [Cours]
- Les **routes directement connectées** : elles apparaissent en premier, sont obligatoires, et n'apparaissent que si l'interface associée est **active**.
- Les **routes statiques** et les **routes dynamiques** (apprises par un protocole de routage).

**Exemple de sortie** [Cours, slide « Les routeurs choisissent (table de routage) »]

```
R1# show ip route
Codes:
C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, FastEthernet0/0
C    192.168.2.0/24 is directly connected, Serial0/0/0
S    192.168.3.0/24 [1/0] via 192.168.2.2
```

**Lecture de la sortie**

| Partie | Signification |
|---|---|
| `Codes:` | Légende des lettres en début de ligne. Elle indique **comment** la route a été apprise. |
| `C` | *Connected* : réseau directement connecté à une interface du routeur. |
| `S` | *Static* : route statique, configurée manuellement. |
| `O`, `R`, `B`, `D` | Routes apprises par **OSPF**, **RIP**, **BGP**, **EIGRP**. |
| `Gateway of last resort is not set` | Aucune **route par défaut** n'est configurée. |
| `192.168.1.0/24` | Réseau de destination, avec son masque (`/24`). |
| `is directly connected, FastEthernet0/0` | Le réseau est joignable directement par l'interface `FastEthernet0/0`. |
| `[1/0]` | Format **[DA/Métrique]** : `1` = distance administrative (route statique), `0` = métrique. |
| `via 192.168.2.2` | Adresse du **routeur suivant** (*next hop*) à qui envoyer le paquet. |

**Lien avec la distance administrative (DA)** [Cours] : à chaque route sont associées deux valeurs, **[DA/Métrique]**. La DA (0 à 255) indique la fiabilité de la source. Le routeur préfère la DA la plus faible.

| Source | DA |
|---|---|
| Connecté | 0 |
| Statique | 1 |
| BGP externe | 20 |
| EIGRP interne | 90 |
| OSPF | 110 |
| RIP | 120 |
| BGP interne | 200 |

**Sources des routes** [Cours, slide « Sources de la table de routage »]
- *Interfaces connectées directement* : ajoutées quand l'interface est **configurée et active**.
- *Routes statiques* : ajoutées à la configuration manuelle, si l'interface de sortie est active.
- *Protocole de routage dynamique* : ajoutées quand EIGRP ou OSPF est mis en œuvre et que les réseaux sont identifiés.

**Erreurs fréquentes** [Ajout]
- Chercher un réseau **connecté** dont l'interface est **down** : il n'apparaît pas dans la table. Vérifier d'abord l'état de l'interface.
- Confondre `C` (réseau branché sur le routeur) et `S` (réseau distant, atteint via un routeur voisin).
- Oublier que `[1/0]` se lit **[DA/Métrique]** : le `1` n'est pas un nombre de sauts.

---

## OSPF (IOS Cisco)

Les trois bases de données d'OSPF [Cours] ont chacune leur commande de consultation :

| Base de données | Aussi appelée | Commande |
|---|---|---|
| Contiguïté | Table de voisinage | `show ip ospf neighbor` |
| États de liens (LSDB) | Table topologique | `show ip ospf database` |
| Réacheminement | Table de routage | `show ip route` |

### show ip protocols

**Syntaxe**

```
R1# show ip protocols
```

**Rôle** [Cours] : afficher les paramètres du protocole de routage actif. Le cours l'utilise pour **lire le Router ID** d'un routeur OSPF.

**Exemple de sortie** [Cours, slide « Identifiant d'un routeur »]

```
R1# show ip protocols
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 192.168.10.5
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  ...résultat omis...
```

**Lecture de la sortie**

| Ligne | Signification |
|---|---|
| `Routing Protocol is "ospf 1"` | Le protocole actif est OSPF, identifié par le numéro de processus `1` |
| `Router ID 192.168.10.5` | **Identifiant du routeur** utilisé par OSPF (une adresse IP) |
| `Number of areas in this router is 1. 1 normal 0 stub 0 nssa` | Le routeur appartient à **1 aire** de type normal. Les types `stub` et `nssa` ne sont pas expliqués dans le cours. |

**Comment le Router ID est choisi** [Cours], par ordre de priorité :

1. l'adresse configurée avec la commande `router-id` d'OSPF ;
2. sinon, l'adresse IP **la plus élevée** parmi les interfaces de **bouclage** (*loopback*) ;
3. sinon, l'adresse IP **active la plus élevée** parmi les **interfaces physiques**.

**Erreur fréquente** [Ajout] : croire qu'on prend toujours l'adresse la plus élevée. Une loopback passe **avant** les interfaces physiques, même avec une adresse plus petite.

### show ip ospf neighbor

**Syntaxe**

```
R1# show ip ospf neighbor
```

**Rôle** [Cours] : afficher la **table de voisinage** (base de contiguïté) : les routeurs voisins avec lesquels une **communication bidirectionnelle** est établie. Cette table est **unique pour chaque routeur**.

**Ce qu'on y lit** [Ajout] : le cours ne donne pas d'exemple de sortie. D'après le fonctionnement d'IOS Cisco, on y trouve en général l'**ID du voisin**, sa **priorité**, son **état** (Down, Init, 2-Way, ExStart, Exchange, Loading, Full), le temps **Dead** restant, l'**adresse** du voisin et l'**interface** de connexion. Vérifie les colonnes exactes sur ton routeur ou dans Packet Tracer avant de les citer.

**Lien avec le cours** : l'état affiché correspond aux **7 états d'une contiguïté** (Down, Init, Two-Way, ExStart, Exchange, Loading, Full). Un voisin en **Full** est « entièrement contigu » (*Fully Adjacent*).

### show ip ospf database

**Syntaxe**

```
R1# show ip ospf database
```

**Rôle** [Cours] : afficher la **base de données d'états de liens** (**LSDB**, table topologique) : la **carte du réseau** construite à partir des LSA reçus. Elle est **identique pour tous les routeurs d'une même zone**.

**Ce qu'on y lit** [Ajout] : le cours ne donne pas d'exemple de sortie. En général, la commande regroupe les LSA **par aire** et par type. Vérifie le format exact sur ton routeur avant de le citer.

**Lien avec le cours** : un routeur qui appartient à plusieurs aires (un **ABR**) garde **une LSDB par aire**, donc la commande affiche plusieurs blocs.

### router-id

**Rôle** [Cours] : définir **manuellement** le Router ID d'un routeur OSPF. C'est la **priorité 1** pour choisir l'identifiant.

**Syntaxe** [Ajout] : les slides citent la commande `router-id` sans montrer la syntaxe complète. Sur Cisco IOS, elle se saisit dans le mode de configuration du processus OSPF :

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
```

- `router ospf 1` : ouvre la configuration du processus OSPF numéro 1 (le numéro est local au routeur).
- `router-id 1.1.1.1` : fixe l'identifiant à `1.1.1.1`.

**À vérifier** : confirme la syntaxe dans ton TP ou ton Packet Tracer avant de la citer comme venant du cours.

**Vérification du résultat** : `show ip protocols` affiche la ligne `Router ID`.
