# Commandes réseau

Fiche de référence des commandes rencontrées dans le cours **Ingénierie des Protocoles Réseaux**.
Seules les commandes étudiées ensemble sont ajoutées.

Légende : **[Cours]** = vient des slides de la professeure ; **[Ajout]** = explication complémentaire, absente des slides.

## Sommaire

- [Routage (IOS Cisco)](#routage-ios-cisco)
  - [show ip route](#show-ip-route)
- [OSPF (IOS Cisco)](#ospf-ios-cisco)
  - [show ip protocols](#show-ip-protocols)
  - [show ip ospf neighbor](#show-ip-ospf-neighbor)
  - [show ip ospf database](#show-ip-ospf-database)
  - [router-id](#router-id)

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
