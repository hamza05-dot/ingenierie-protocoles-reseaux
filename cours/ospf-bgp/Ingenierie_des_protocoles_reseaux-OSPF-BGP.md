# Ingénierie des protocoles réseaux

**Hanen BOUHADDA** — Hanene.bouhadda@supcom.tn

---

## Routage

![Routeurs interconnectant bureau à domicile, site central et succursale](figures/p02-routeurs-interconnexion.png)

Les routeurs interconnectent les réseaux :

- Un routeur permet de relier un réseau à un autre.
- Les routeurs peuvent connecter plusieurs réseaux.
- Ils ont plusieurs interfaces, chacune sur un réseau IP différent.

Le routeur est responsable de la transmission de paquets à travers différents réseaux.

- Les routeurs doivent transmettre ces paquets rapidement.
- L'efficacité des communications inter-réseaux dépend, en grande partie, de la capacité des routeurs à transférer des paquets de la manière la plus efficace possible.
- Les périphériques sur différents réseaux ne peuvent communiquer que si le routeur est capable d'acheminer des paquets entre les réseaux.


---

## Systèmes autonomes

![Système autonome](figures/p03-systemes-autonomes.png)

Un réseau IP, ou tout autre réseau, contrôlé par un ou plusieurs opérateurs avec une politique claire qui régit la façon dont les décisions de routage sont prises.

---

## Principe de base du routage

![Détermination du chemin et commutation](figures/p04-principe-routage.png)

Le principe de base du routage est synthétisé par les deux étapes suivantes :

- **Détermination du chemin** : la couche réseau utilise une table de routage pour déterminer quel est le meilleur chemin à emprunter pour atteindre le réseau de destination. Le principe de métrique est utilisé afin d'offrir une mesure de qualité pour un chemin.
- **Commutation** : la fonction de commutation permet à un routeur d'accepter un paquet d'une interface et de le transmettre par le biais d'une autre interface. Le paquet pris en charge à une interface est retransmis via une autre interface représentant le meilleur chemin vers le réseau de destination.

---

## La métrique

- La métrique est une mesure de la « distance » qui sépare un routeur d'un réseau de destination.
- Elle peut correspondre :
  - au nombre de sauts IP nécessaires pour atteindre le réseau destination, comme dans **RIP** ;
  - à un coût numérique qui dépend de la bande passante des liens franchis, comme dans **OSPF** ;
  - au résultat d'un calcul plus complexe, qui tient compte de la charge, du délai, du MTU, etc.
  - Le protocole **EIGRP** (propriétaire Cisco) n'utilise pas le MTU pour le calcul des métriques.
- Quand plusieurs chemins vers une même destination sont possibles, le protocole préférera celui dont la métrique est la plus faible.

---

## Les routeurs choisissent les meilleurs chemins

- Ils déterminent le meilleur chemin pour l'envoi des paquets. Ils utilisent leur table de routage pour déterminer le chemin.
- Ils transfèrent les paquets vers leur destination.
- Ils transmettent les paquets vers l'interface indiquée dans la table de routage.
- Ils encapsulent les paquets et les transfèrent vers leur destination.
- Ils utilisent des routes statiques et des protocoles de routage dynamique pour découvrir les réseaux distants et créer leurs tables de routage.

---

## Les routeurs choisissent (table de routage)

- Le routeur examine l'adresse destination pour transmettre le paquet vers la bonne destination.
- Le routeur consulte le contenu de sa table de routage pour déterminer le chemin du paquet.
- La table de routage comporte alors :
  - Des **routes directement connectées** : elles sont les premières à apparaître dans la table. Elles sont obligatoires. Elles n'apparaissent que si les interfaces auxquelles elles sont associées sont actives.
  - Des **routes statiques**, des **routes dynamiques**.

![Exemple de table de routage sur R1](figures/p07-table-routage-show-ip-route.png)

Exemple de sortie de `show ip route` sur R1 :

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

---

## Les routeurs choisissent (suite) — Distance administrative

- Seules les routes statiques et dynamiques concernent les réseaux distants ; à chaque route sont associées les deux valeurs **[DA/Métrique]**.
- Quand la métrique permet de choisir la route la plus pertinente, la **distance administrative** permet d'établir le mode d'apprentissage de route préféré. Sa valeur est comprise entre 0 et 255 ; le routeur privilégie la route à distance administrative la plus faible.
- Route directement connectée : DA = 0 (une confiance absolue).
- Route statique : DA = 1.
- Route issue de RIP : DA = 120.
- DA = 255 → source non fiable, la route n'est pas installée dans la table de routage.

---

## Distance administrative

Lorsqu'un routeur contient deux chemins ou plus vers une destination avec des métriques à coût égal, le routeur transmet les paquets en utilisant de manière égale les deux chemins.

Si plusieurs chemins pour une même destination sont configurés sur un routeur, celui de la table de routage possède la meilleure distance administrative (AD).

- La distance administrative indique la « fiabilité ».
- Plus la distance administrative est faible, plus la route est fiable.

| Origine de la route | Distance administrative |
|---|---|
| Connecté | 0 |
| Statique | 1 |
| Route récapitulative EIGRP | 5 |
| BGP externe | 20 |
| EIGRP interne | 90 |
| IGRP | 100 |
| OSPF | 110 |
| Protocole de routage IS-IS | 115 |
| RIP | 120 |
| EIGRP externe | 170 |
| BGP interne | 200 |

---

## Passerelles par défaut

![Passerelle par défaut](figures/p10-passerelle-par-defaut.png)

Pour permettre l'accès au réseau, il faut configurer les périphériques avec les informations d'adresse IP suivantes :

- **Adresse IP** : identifie un hôte unique sur un réseau local.
- **Masque de sous-réseau** : identifie le sous-réseau du réseau de l'hôte.
- **Passerelle par défaut** : identifie le routeur auquel un paquet est envoyé lorsque la destination n'est pas sur le même sous-réseau du réseau local.


---

## Sources de la table de routage

![Réseaux connectés directement et réseaux distants](figures/p11-sources-table-routage.png)

- La commande `show ip route` affiche le contenu de la table de routage.
- **Interfaces de liaisons locales** : ajoutées à la table de routage lors de leur configuration.
- **Interfaces connectées directement** : ajoutées à la table de routage lorsqu'elles sont configurées et actives.
- **Routes statiques** : ajoutées lors de leur configuration manuelle et quand l'interface de sortie est active.
- **Protocole de routage dynamique** : ajouté lorsque le protocole EIGRP ou OSPF est mis en œuvre et que les réseaux sont identifiés.


---

## Fonction des protocoles de routage dynamique

Les protocoles de routage dynamique ont plusieurs fonctions, dont :

- La détection des réseaux distants
- L'actualisation des informations de routage
- Le choix du meilleur chemin vers des réseaux de destination
- La capacité à trouver un nouveau meilleur chemin si le chemin actuel n'est plus disponible

Les protocoles de routage dynamique se composent principalement des éléments suivants :

- **Messages de protocoles de routage** : les protocoles de routage utilisent différents types de messages pour découvrir les routeurs voisins, échanger des informations de routage et effectuer d'autres tâches afin d'obtenir et de gérer des informations précises relatives au réseau.
- **Structures de données** : pour fonctionner, les protocoles de routage utilisent généralement des tables ou des bases de données. Ces informations sont conservées dans la mémoire vive.
- **Algorithme** : responsable de décider sur quelle ligne de sortie et vers quel nœud suivant un paquet entrant doit être retransmis.

---

## Fonctionnement des protocoles de routage dynamique

D'une manière générale, le fonctionnement d'un protocole de routage dynamique peut être décrit de la manière suivante :

1. Le routeur envoie et reçoit des messages de routage sur ses interfaces pour découvrir des réseaux distants.
2. Le routeur partage les messages et les informations de routage avec les autres routeurs qui utilisent le même protocole de routage.
3. Les routeurs calculent les meilleurs chemins vers les réseaux distants.
4. Lorsqu'un routeur détecte un changement de topologie, le protocole de routage peut l'annoncer aux autres routeurs afin de définir un autre chemin éventuel.

---

## Routage dynamique

![IGP et EGP entre systèmes autonomes](figures/p14-igp-egp-as.png)

- **Protocole de routage** : système de communication entre routeurs pour mettre à jour les tables de routage (RIP, IGRP, OSPF).
- **Système autonome (AS)** :
  - Un système autonome est un ensemble de réseaux gérés par un administrateur commun et partageant une stratégie de routage commune.
  - Un AS est perçu de l'extérieur comme une entité unique.
  - Un AS se voit attribuer un numéro d'identification unique (nombre à 16 bits).
- **Deux familles** :
  - **IGP** (Interior Gateway Protocol) : opèrent dans un même AS.
  - **EGP** (Exterior Gateway Protocol) : relient différents systèmes autonomes.


---

## Classification des protocoles de routage

**Protocoles à vecteur de distance**

- Déterminent la direction et la distance vers n'importe quelle liaison de l'inter-réseau.
- Envoi périodique de la table de routage aux routeurs adjacents.
- Exemples : RIP, IGRP, EIGRP.

**Protocoles à états de liens**

- Répondent au moindre changement en envoyant des mises à jour (LSA) aux voisins à la suite de n'importe quel changement.
- Envoi périodique de messages d'actualisation d'états de liens.
- Diffusion des LSA : base de données transcrivant la topologie du réseau.
- Création, à partir de la base, des entrées dans la table de routage en privilégiant le chemin le plus court.
- Exemples : OSPF, IS-IS.

![Arbre de classification des protocoles de routage dynamique](figures/p15-classification-protocoles.png)


```
Protocoles de routage dynamique
├── IGP (Interior Gateway Protocols)
│   ├── Vecteur de distance
│   │   ├── RIPv1 → RIPv2
│   │   └── IGRP  → EIGRP
│   └── État de liens
│       ├── OSPF
│       └── IS-IS
└── EGP (Exterior Gateway Protocols)
    └── BGP
```

---

## Routage hiérarchique

![Routeurs de bordure entre systèmes autonomes](figures/p16-routage-hierarchique.png)

Chaque domaine est représenté et connu du reste du réseau par un nœud, dit **routeur de bordure**, qui supporte à la fois un protocole intérieur au domaine et un protocole externe au domaine. Chaque domaine est autonome et peut mettre en œuvre un protocole de routage interne différent.

---

## Protocoles de routage IGP et EGP

- **Protocoles IGP (Interior Gateway Protocol)** :
  - Utilisés pour le routage à l'intérieur d'un AS.
  - Sont notamment RIP, EIGRP, OSPF et IS-IS.
- **Protocoles EGP (Exterior Gateway Protocols)** :
  - Utilisés pour le routage entre AS.
  - Protocole de routage officiel utilisé par Internet (BGP).

![AS-1 (EIGRP), AS-2 (OSPF), AS-3 (RIP), ISP-1 et ISP-2 reliés par BGP](figures/p17-igp-egp-bgp.png)


---

## Routage : généralités — types d'algorithmes de routage dynamique

- **Routage à vecteur de distance (Distance Vector)** : méthodes itératives par transmission de table de routage. Chaque routeur :
  - transmet sa table de routage initiale à ses voisins immédiats ;
  - fusionne sa table avec celles reçues de ses voisins ;
  - en cas de modification, transmet sa table de nouveau à ses voisins immédiats.
  - Exemples : RIP, EIGRP.
- **Routage à état de liaison (Link State)** : méthodes non itératives par transmission d'état des liaisons. Chaque routeur :
  - transmet l'état de ses liaisons à ses voisins immédiats ;
  - retransmet les informations reçues de ses voisins à ses autres voisins ;
  - calcule sa table de routage.
  - Exemples : OSPF, IS-IS.

---

# Protocole OSPF

## Protocole OSPF

Protocole de routage à état de liens :

- Routage **IGP** (Interior Gateway Protocol) interne à un système autonome.
- Routage hiérarchisé : un système autonome (AS) est découpé en zones ou aires (« area »).
- Une zone est un ensemble de réseaux contigus. Chaque zone se comporte comme un réseau indépendant.
- Mesure de la distance avec les voisins à partir de la bande passante :
  - Coût(lien) = BP(référence) / BP(lien), par défaut BP(référence) = 10^8 bits/s.
- Le coût d'une route OSPF est la valeur cumulée depuis un routeur jusqu'au réseau de destination.

*Fonctionnalités du protocole OSPF : sans classe, efficace, convergence rapide, évolutif, sécurisé.*

![Fonctionnalités du protocole OSPF](figures/p19-fonctionnalites-ospf.png)

---

## Routage hiérarchique (OSPF)

Avec un réseau de grande taille, on risque d'avoir :

- Un *overhead* du trafic dû au transit des informations de routage ;
- Des calculs de route longs (CPU) et un besoin de RAM important (coût).

OSPF utilise un routage hiérarchique basé sur le découpage du réseau en **aires** (réseaux contigus) :

- Reliées par une dorsale (backbone).
- Chaque aire constitue un ensemble indépendant de réseaux :
  - La table des liaisons (Link State) ne contient que les liaisons de l'aire ;
  - Le protocole d'inondation s'arrête aux frontières de l'aire ;
  - Les routeurs ne calculent que les routes internes de l'aire ;
  - Il existe des *border routers* appartenant à plusieurs aires (aire et backbone en général) ; ils transmettent les informations récapitulatives des aires qu'ils relient.

---

## Métrique OSPF = coût

- Coût = bande passante de référence / bande passante des interfaces (la bande passante de référence par défaut est 10^8).
- Coût = 100 000 000 bits/s / bande passante des interfaces en bits/s.
- La bande passante de référence peut être réglée.
- Le coût d'une route OSPF correspond à la valeur cumulée entre un routeur et le réseau de destination.

| Type d'interface | Bande passante de référence (bits/s) | Bande passante par défaut (bits/s) | Coût |
|---|---|---|---|
| 10 Gigabit Ethernet (10 Gbit/s) | 100 000 000 | 10 000 000 000 | 1 |
| Gigabit Ethernet (1 Gbit/s) | 100 000 000 | 1 000 000 000 | 1 |
| Fast Ethernet (100 Mbit/s) | 100 000 000 | 100 000 000 | 1 |
| Ethernet (10 Mbit/s) | 100 000 000 | 10 000 000 | 10 |
| Série (1,544 Mbit/s) | 100 000 000 | 1 544 000 | 64 |
| Série (128 kbit/s) | 100 000 000 | 128 000 | 781 |
| Série (64 kbit/s) | 100 000 000 | 64 000 | 1562 |

*Remarque : 10 Gigabit Ethernet, Gigabit Ethernet et Fast Ethernet ont un coût identique (1) à cause de la bande passante de référence par défaut.*

---

## Composants du protocole OSPF

Les messages OSPF sont utilisés pour créer et gérer **trois bases de données OSPF** :

| Base de données | Tableau | Description |
|---|---|---|
| Base de données de contiguïté | Table de voisinage | Répertorie tous les routeurs voisins avec lesquels un routeur a établi une communication bidirectionnelle. Cette table est unique pour chaque routeur. Accessible via la commande `show ip ospf neighbor`. |
| Base de données d'états de liens (LSDB) | Table topologique | Liste des informations relatives à tous les autres routeurs du réseau. La base de données représente le réseau LSDB. Tous les routeurs au sein d'une zone possèdent des LSDB identiques. Accessible via la commande `show ip ospf database`. |
| Base de données de réacheminement | Table de routage | Liste de routes générée lors de l'exécution d'un algorithme sur la base de données d'états de liens. La table de routage de chaque routeur est unique et contient des informations sur les modalités (la façon et l'endroit) d'envoi des paquets aux autres routeurs. Accessible via la commande `show ip route`. |

---

## Composants du protocole OSPF (algorithme SPF)

![Base de données, algorithme, arborescence SPF](figures/p23-algorithme-spf.png)

- Le routeur crée la table topologique à l'aide des résultats des calculs basés sur l'**algorithme SPF de Dijkstra**. L'algorithme SPF est basé sur le coût cumulé permettant d'atteindre une destination.
- L'algorithme SPF crée une **arborescence SPF** en plaçant chaque routeur à la racine de l'arborescence et en calculant le plus court chemin vers chaque nœud.
- L'arborescence SPF est ensuite utilisée pour calculer les meilleures routes. Le protocole OSPF insère les meilleures routes dans la base de données de réacheminement, qui est utilisée pour créer la table de routage.

---

## Les messages OSPF

- **Hello** : les paquets Hello servent à établir puis à maintenir la contiguïté avec d'autres routeurs OSPF.
- **DBD** : le paquet de description de base de données (Database Description) contient une liste abrégée de la BD d'état des liaisons du routeur expéditeur et est utilisé pour contrôler la synchronisation de cette base entre routeurs.
- **LSR** : les routeurs de destination peuvent demander plus d'informations sur n'importe quelle entrée de la DBD, en envoyant une requête LSR (Link-State Request).
- **LSU** : les paquets LSU (Link-State Update) sont utilisés pour répondre aux LSR, ainsi que pour annoncer de nouvelles informations. Les LSU contiennent sept types différents de LSA (Link-State Advertisements).
- **LSAck** : lors de la réception d'une LSU, le routeur envoie un LSAck (Link-State Acknowledgement) pour confirmer la bonne réception du LSU.

---

## Conditions de contiguïté

- Les paquets Hello d'OSPF sont envoyés périodiquement sur toutes les interfaces pour déterminer s'il existe des voisins sur ces liaisons.
- Un lien de voisinage est établi entre deux routeurs R1 et R2 **si et seulement si** :
  - Intervalle Hello 1 = Intervalle Hello 2
  - Intervalle Dead 1 = Intervalle Dead 2
  - Type de réseau 1 = Type de réseau 2
- **Hello Time** indique la fréquence à laquelle un routeur OSPF envoie des paquets Hello. Par défaut, les paquets OSPF Hello sont envoyés toutes les **10 secondes** sur les segments à accès multiple et point à point et toutes les **30 secondes** sur les segments avec tout autre type d'accès.
- **Dead Time** : durée pendant laquelle le routeur attendra un paquet Hello OSPF du voisin avant de déclarer le voisin hors service. Cette valeur est réinitialisée lorsque l'interface reçoit un paquet Hello.

---

## Paquet Hello

![Format du paquet Hello OSPF](figures/p26-paquet-hello.png)

Le paquet de type 1 du protocole OSPF correspond au paquet Hello. Les paquets Hello sont utilisés pour effectuer les opérations suivantes :

- Découvrir des voisins OSPF et établir des contiguïtés.
- Annoncer les paramètres sur lesquels les deux routeurs doivent s'accorder pour devenir voisins.
- Choisir le routeur désigné (**DR**) et le routeur désigné de secours (**BDR**) sur les réseaux à accès multiple, de type Ethernet. Les liens point-à-point ne nécessitent pas de routeur DR ou BDR.

Structure du paquet Hello :

- **En-tête OSPF** : Version, Type = 1, Packet Length, Router ID, Area ID, Checksum, AuType, Authentication.
- **Données spécifiques Hello** : Network Mask, Hello Interval, Option, Router Priority, Dead Interval, Designated Router (DR), Backup Designated Router (BDR), List of Neighbor(s).

---

## Conditions de contiguïté (suite)

- Le paquet Hello est envoyé à l'adresse de multidiffusion réservée **224.0.0.5** (tous les routeurs OSPF IPv4). Seuls les routeurs OSPFv2 traitent ces paquets.
- Lorsqu'un routeur voisin OSPF compatible reçoit un paquet Hello avec un ID de routeur qui ne figure pas dans sa liste de voisins, le routeur destinataire tente d'établir une contiguïté avec le routeur initiateur.

---

## Fonctionnement des états de liens

**1. Échange de paquets Hello** — Les routeurs échangent des paquets Hello. Si un voisin est présent, le routeur OSPF tente d'établir une contiguïté de voisinage avec celui-ci.

![Les routeurs échangent des paquets Hello](figures/p28-echange-hello.png)

**2. Échange de LSA** — Les routeurs échangent des LSA :

- Les LSA contiennent l'état et le coût de chaque lien connecté directement.
- Les routeurs transmettent leurs LSA aux voisins contigus.
- Les voisins contigus recevant des LSA les diffusent immédiatement aux autres voisins connectés directement, jusqu'à ce que tous les routeurs de la zone aient tous les LSA.

![Les routeurs échangent des LSA](figures/p29-echange-lsa.png)

**3. Arborescence SPF de R1** — Les meilleurs chemins sont insérés dans la table de routage à partir de l'arborescence SPF.

![Contenu de l'arborescence SPF de R1](figures/p30-arborescence-spf.png)

| Destination | Chemin le plus court | Coût |
|---|---|---|
| 10.5.0.0/16 | R1 → R2 | 22 |
| 10.6.0.0/16 | R1 → R3 | 7 |
| 10.7.0.0/16 | R1 → R3 | 15 |
| 10.8.0.0/16 | R1 → R3 → R4 | 17 |
| 10.9.0.0/16 | R1 → R2 | 30 |
| 10.10.0.0/16 | R1 → R3 → R4 | 25 |
| 10.11.0.0/16 | R1 → R3 → R4 → R5 | 27 |

---

## Fonctionnement du protocole OSPF — états d'une contiguïté

| État | Description |
|---|---|
| **Down** | Aucun paquet Hello reçu = Down. Le routeur envoie des paquets Hello. Transition vers l'état Init. |
| **Init** | Les paquets Hello sont reçus du voisin. Ils contiennent des ID de routeur du routeur expéditeur. Transition vers l'état Two-Way. |
| **Two-Way** | La communication entre les deux routeurs est bidirectionnelle. Sur les liens à accès multiple, les routeurs choisissent un DR et un BDR. Transition vers l'état ExStart. |
| **ExStart** | Sur les réseaux point à point, les deux routeurs décident quel routeur initiera l'échange de paquets DBD et décident du numéro de séquence de paquets DBD initial. |
| **Exchange** | Les routeurs échangent des paquets DBD. Si d'autres informations de routeur sont nécessaires, passage à l'état Loading. Sinon, passage à l'état Full. |
| **Loading** | Les paquets LSR et LSU permettent d'obtenir des informations supplémentaires sur les routes. Les routes sont traitées à l'aide de l'algorithme SPF. Transition vers l'état Full. |
| **Full** | La base de données d'état de liaison du routeur est entièrement synchronisée (*Fully Adjacent Neighbors*). |

Illustrations (R1 RID 1.1.1.1 ↔ R2 RID 2.2.2.2) :

![1 : état Down](figures/p31-etat-down.png)

![2 : état Init](figures/p31-etat-init.png)

![3 : état 2-Way](figures/p32-etat-two-way.png)

![4 : état ExStart](figures/p33-etat-exstart.png)

![5 : état Exchange](figures/p34-etat-exchange.png)

![6 : état Loading](figures/p35-etat-loading.png)

![7 : état Full](figures/p36-etat-full.png)

---

## Identifiant d'un routeur

Un ID de routeur est tout simplement une adresse IP. Il est défini suivant la priorité suivante :

1. L'adresse IP configurée à l'aide de la commande `router-id` du protocole OSPF.
2. Si `router-id` n'est pas configuré, le routeur choisit l'adresse IP la plus élevée parmi ses interfaces de bouclage (loopback) IP.
3. Si aucune interface de bouclage n'est configurée, le routeur choisit l'adresse IP active la plus élevée parmi ses interfaces physiques.

Exemple :

```
R1# show ip protocols
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 192.168.10.5
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
***résultat omis***
```

![Router ID dans la sortie de show ip protocols](figures/p37-router-id.png)

---

## Classification des routeurs

![AS 65001 : Area 0, Area 1 et Area 2 (LSDB par zone)](figures/p38-classification-areas.png)


- Les routeurs de zones différentes ont des LSDB différentes.
- Tous les routeurs de l'area 0 ont la même LSDB.
- Tous les routeurs de l'area 1 ont la même LSDB.
- Tous les routeurs de l'area 2 ont la même LSDB.

Types de routeurs OSPF :

- **Routeur inter-zones** (*Area Border Router*, ABR) : routeur appartenant à plusieurs aires, maintient des BDD de topologie différentes pour chaque aire.
- **Routeur intra-zone fédérateur** (*Backbone Router*, BR) : routeur de l'area 0.
- **Routeur intra-zone interne** (*Internal Router*, IR) : routeur interne à une zone.
- **Routeur inter-systèmes autonomes** (*Autonomous System Boundary Router*, ASBR) : routeur frontière de l'AS qui apprend les routes extérieures à l'AS (par EGP, BGP…).

![Aires OSPF et area 0 (backbone)](figures/p39-types-routeurs-ospf.png)

![Types de routeurs OSPF : ABR, BR, IR, ASBR](figures/p40-types-routeurs-ospf-aires.png)

---

## Synchronisation des bases de données OSPF

Il s'agit d'un processus en trois étapes :

1. **Décider du premier routeur** : le routeur avec l'ID de routeur le plus élevé envoie son DBD en premier.
2. **DBD Exchange** : autant que nécessaire pour transmettre la base de données. L'autre routeur doit reconnaître chaque DBD avec un paquet LSAck.
3. **Envoyer un LSR** : chaque routeur compare les informations DBD avec la LSDB locale. Si le DBD contient des informations de liaison plus récentes, le routeur passe à l'état Loading.

Une fois que tous les LSR ont été échangés et satisfaits, les routeurs sont considérés comme synchronisés et dans un état **Full**. Les mises à jour (LSU) sont envoyées :

- En cas de détection d'une modification (mises à jour incrémentielles) ;
- Toutes les 30 minutes.

---

## La nécessité d'un DR

Les réseaux à accès multiple peuvent présenter deux problématiques pour le protocole OSPF concernant l'inondation des LSA :

- **Création de plusieurs contiguïtés** : les réseaux Ethernet peuvent interconnecter plusieurs routeurs OSPF sur une liaison commune. La création de contiguïtés avec chaque routeur entraînerait un nombre excessif de LSA échangées entre les routeurs d'un même réseau.
- **Diffusion massive de paquets LSA** : les routeurs à état de liens diffusent leurs paquets LSA chaque fois que le protocole OSPF est initialisé, ou lorsqu'une modification topologique se produit. L'inondation pourrait devenir excessive.

Nombre de contiguïtés = n (n − 1) / 2, où n est le nombre de routeurs. Exemple : 5 (5 − 1) / 2 = **10 contiguïtés**.

![Contiguïtés sur un réseau à accès multiple](figures/p42-necessite-dr.png)

### Inondation de la LSA avec un DR

- Une augmentation du nombre de routeurs sur un réseau à accès multiple augmente également le nombre de LSA échangés entre les routeurs. Cette inondation de LSA a un impact significatif sur le fonctionnement de l'OSPF.
- Si chaque routeur d'un réseau à accès multiple devait envoyer une LSA, puis accuser réception de toutes les LSA qu'il a reçues de tous les routeurs de ce réseau, le trafic réseau deviendrait chaotique. Sur un réseau à accès multiple, le protocole OSPF choisit donc un **DR** qui sera le point de collecte et de distribution pour les LSA envoyées et reçues. Un **BDR** est également sélectionné en cas de panne du routeur DR. Tous les autres routeurs deviennent des **DROTHERS**. Un DROTHER est un routeur qui n'est ni le routeur DR ni le routeur BDR.
- **Remarque** : le routeur désigné est utilisé uniquement pour la diffusion des paquets LSA. Le routeur utilisera toujours le meilleur routeur de saut suivant indiqué dans la table de routage pour l'envoi de tous les autres paquets.

![Exemple : R2 = DR, R3 = BDR, R4 et R5 = DROther](figures/p44-dr-bdr-exemple.png)


---

## Processus de sélection de DR/BDR

- **Designated Router (DR)** : routeur avec la priorité d'interface OSPF la plus élevée.
- **Backup Designated Router (BDR)** : routeur dont la priorité d'interface OSPF est la deuxième plus élevée.

Règles :

- Les routeurs du réseau sélectionnent comme DR le routeur dont la priorité d'interface est la plus élevée.
- Le routeur dont la priorité d'interface est en deuxième position est sélectionné comme BDR.
- La priorité peut être tout nombre compris entre 0 et 255. Un routeur de priorité 0 ne peut pas devenir DR.
- Si les priorités d'interface sont identiques, le routeur dont l'ID est le plus élevé est sélectionné en tant que DR. Le routeur dont l'ID est le deuxième plus élevé est le BDR.

---

# Protocole BGP

## Les réseaux BGP

- **Border Gateway Protocol (BGP)** : protocole de routage utilisé pour échanger des informations de routage entre les différents réseaux. BGP est toujours utilisé comme le protocole de routage de choix entre FAI.
- Le système autonome (AS) est la pierre angulaire de BGP ; il est utilisé pour identifier de façon unique les réseaux ayant une politique de routage commune.
- Largement utilisé pour le backbone Internet.
- Il est conçu pour prendre en charge de grands volumes de données et dispose de possibilités étendues de choix de la meilleure route.
- Certaines extensions de BGP permettent l'échange de routes IPv6 grâce à l'extension multiprotocole (**MP-BGP**).
- Il existe deux versions de BGP : **Interior BGP (iBGP)** et **Exterior BGP (eBGP)**. iBGP est utilisé à l'intérieur d'un Autonomous System, alors que eBGP est utilisé entre deux AS.

---

## Utilisation de BGP

- BGP est principalement utilisé entre les opérateurs et fournisseurs d'accès Internet pour l'échange de routes.
- La plupart des utilisateurs finaux d'Internet n'ont qu'une seule connexion à un fournisseur d'accès Internet. Dans ce cas, BGP est inutile car une route par défaut est suffisante.
- Cependant, une entreprise qui serait connectée de façon redondante à plusieurs FAI (*multi-homing*) pourrait obtenir un numéro de système autonome propre et établir des sessions BGP avec chacun des fournisseurs.

---

## Fonctionnement BGP

- Les connexions entre deux voisins BGP (*neighbours* ou *peers*) sont configurées explicitement entre deux routeurs.
- Ils communiquent alors entre eux via une **session TCP sur le port 179** initiée par l'un des deux routeurs.
- BGP est le seul protocole de routage à utiliser TCP comme protocole de transport.
- **Pourquoi TCP ?** TCP fournit notamment :
  - une connexion fiable ;
  - le contrôle des erreurs ;
  - le contrôle de flux ;
  - la retransmission des données perdues.
- BGP n'a donc pas besoin de gérer lui-même la retransmission des messages.

---

## Fonctionnement BGP — eBGP et iBGP

- Les connexions eBGP sont établies sur des connexions point-à-point ou sur des réseaux locaux.
- Si la liaison physique est rompue, la session eBGP l'est également, et tous les préfixes appris par celle-ci sont annoncés comme supprimés et retirés de la table de routage.
- En cas de rupture d'un lien physique, la session iBGP reste active si un lien alternatif existe et si un protocole de routage interne dynamique (IGP) est employé (par exemple OSPF).
- **e-BGP** (external BGP) : communication entre deux passerelles d'AS différents.
- **i-BGP** (internal BGP) : communication entre deux passerelles d'un même AS.

---

## Fonctionnement BGP — messages principaux

Les échanges entre routeurs BGP se font via 3 messages principaux :

- **OPEN** : lorsque la session est établie, le routeur diffuse ses informations (AS joignables, routes).
- **UPDATE** : si des modifications de topologie arrivent, les mises à jour sont faites à travers ce type de message.
- **KEEPALIVE** : message régulier qui permet de faire savoir que le routeur est toujours en état de fonctionnement. Dans la norme BGP, ce message est envoyé toutes les 30 secondes. Si trois KEEPALIVE consécutifs sont manqués, le routeur est considéré en panne.

![AS 10, AS 20 et AS 30 : sessions e-BGP et i-BGP](figures/p50-messages-bgp-topologie.png)


---

## Fonctionnement BGP — iBGP et full mesh

- Dans iBGP, les routes ne sont pas transitives, c'est-à-dire qu'une route reçue via iBGP n'est pas transmise aux voisins iBGP.
- Cela implique que tous les routeurs BGP au sein d'un AS doivent établir des connexions entre eux (**full mesh**).
- Cela pose un problème d'échelle car le nombre de connexions augmente selon le carré du nombre de routeurs présents dans l'AS.
- Deux solutions sont disponibles pour passer outre cette limite :
  - les **route reflectors** ;
  - les **confédérations**.

---

## Fonctionnement BGP — Route reflectors et confédérations

**Route reflectors**

- Cette extension protocolaire permet de réduire le nombre de connexions nécessaires au sein d'un AS.
- Un seul routeur (ou deux routeurs pour la redondance) établit des sessions avec tous les autres routeurs de son groupe.
- Les autres routeurs (ses clients) n'ont besoin que de se connecter à lui.

**Confédérations**

- Utilisées dans les très grands réseaux où l'AS est subdivisé en petits AS internes.
- Chaque sous-AS fonctionne comme un petit AS interne. Les routeurs d'un même sous-AS peuvent utiliser iBGP, tandis que les sous-AS communiquent entre eux avec des mécanismes BGP adaptés aux confédérations.
- Les confédérations peuvent être utilisées conjointement avec les route reflectors.
- eBGP est utilisé entre les confédérations.
- Les confédérations sont masquées quand le préfixe est annoncé en dehors de l'AS principal.
- Objectifs : réduire le nombre de sessions BGP et faciliter l'administration d'un très grand réseau.

![AS 100 avec sous-AS 65050 et 65100, route reflectors (RR), iBGP et eBGP](figures/p53-route-reflectors.png)


---

## Messages BGP

- **OPEN** : utilisé dès que la connexion TCP est établie entre les voisins BGP ; permet d'échanger des informations telles que les numéros d'AS respectifs et de négocier les capacités de chacun des pairs.
- **KEEPALIVE** : maintient la session ouverte. Par défaut, ce message est envoyé toutes les 30 secondes.
- **UPDATE** : permet l'annonce de nouvelles routes ou le retrait de routes. Un délai de 90 secondes sans message UPDATE ni KEEPALIVE reçu entraîne la fermeture de la session.
- **NOTIFICATION** : message de fin de session BGP suite à une erreur.
- **ROUTE-REFRESH** : la capacité de rafraîchissement des routes est négociée dans le message OPEN et permet de demander de réannoncer certains préfixes après une modification de la politique de filtrage.

---

## Automate à états finis

Le logiciel permettant de gérer les échanges de route doit implémenter un automate fini constitué de **six états** liés par **treize événements**. Les automates dialoguent entre eux grâce aux messages précédents.

Les différents états sont : **Idle**, **Connect**, **Active**, **OpenSent**, **OpenConfirm**, **Established**.

Les changements d'états et le comportement attendus sont les suivants :

- **Idle**
  - Dans cet état, le processus refuse les connexions et n'alloue aucune ressource.
  - Quand l'événement de démarrage est reçu, le processus initie les ressources et une connexion avec les voisins configurés, et écoute les connexions entrantes sur le port TCP 179 et bascule dans l'état Connect.
  - En cas d'erreur, la connexion est coupée et le processus retourne dans l'état Idle.
- **Connect**
  - Attend que la connexion TCP soit établie, puis envoie le message OPEN et bascule dans l'état OpenSent.
  - En cas d'erreur, attend un délai prédéfini et continue à écouter sur le port 179 puis bascule dans l'état Active.
- **Active**
  - Tente d'établir une connexion TCP avec le voisin.
  - En cas de réussite, envoie le message OPEN et bascule dans l'état Connect.
  - Tout autre événement provoque le retour dans l'état Idle.
- **OpenSent**
  - Le message OPEN a été envoyé et BGP attend le message OPEN en retour.
  - S'il ne se produit pas d'erreur, BGP envoie un KEEPALIVE et bascule dans OpenConfirm.
  - Dans les autres cas, BGP envoie un message NOTIFICATION et retourne dans l'état Idle.
- **OpenConfirm**
  - Attend un message KEEPALIVE et bascule alors en Established.
  - Si un message NOTIFICATION est reçu, BGP retourne dans l'état Idle.
- **Established**
  - La connexion BGP est établie, les messages UPDATE et KEEPALIVE peuvent être échangés.
  - Un message NOTIFICATION cause le retour dans l'état Idle.

![Automate à états finis de BGP](figures/p59-automate-bgp.png)

---

## Préfixe BGP — attributs

Chaque préfixe dans BGP est associé à un certain nombre d'attributs qui sont classés en quatre types différents :

- **Well-Known Mandatory (WM)** : ces attributs doivent être pris en charge et propagés.
- **Well-Known Discretionary (WD)** : doivent être pris en charge, la propagation est optionnelle.
- **Optional Transitive (OT)** : pas nécessairement pris en charge mais propagés.
- **Optional Nontransitive (ON)** : pas nécessairement pris en charge ni propagés, peuvent être complètement ignorés s'ils ne sont pas pris en charge.

| Attribut | Type | Description |
|---|---|---|
| Next Hop | WM | Adresse IP du voisin eBGP |
| AS Path | WM | Liste ordonnée des systèmes autonomes traversés |
| Origin | WM | Origine de la route (IGP, EGP ou Incomplète) |
| Local Preference | WD | Métrique destinée aux routeurs internes en vue de préférer certaines routes externes |
| Atomic Aggregate | WD | Liste des AS supprimés après une agrégation |
| Aggregator | OT | Identificateur et AS du routeur qui a réalisé l'agrégation |
| Community | OT | Marquage de route |
| Cluster ID | ON | Cluster d'origine |
| Multiple Exit Discriminator (MED) | ON | Métrique destinée aux routeurs externes en vue de préférer certaines routes internes |
| Originator ID | ON | Identificateur du route reflector |

---

## Limitations de BGP

- BGP ne dispose pas d'un système d'équilibrage de la charge entre plusieurs liens et ne tient pas compte de la congestion éventuelle des liens.
- Si un AS est connecté à plusieurs fournisseurs de transit vers Internet, il se peut que certains soient congestionnés tandis que d'autres sont peu utilisés.
- Un AS a peu d'influence sur les décisions prises par un autre AS et ne dispose pas de contrôle fin de l'équilibrage du trafic entrant.

---

## Protocoles de routage IGP et EGP (récapitulatif)

- **Protocoles IGP (Interior Gateway Protocol)** :
  - Utilisés pour le routage à l'intérieur d'un AS.
  - Sont notamment RIP, EIGRP, OSPF et IS-IS.
- **Protocoles EGP (Exterior Gateway Protocols)** :
  - Utilisés pour le routage entre AS.
  - Protocole de routage officiel utilisé par Internet.

![AS-1 (EIGRP), AS-2 (OSPF), AS-3 (RIP), ISP-1 et ISP-2 reliés par BGP](figures/p17-igp-egp-bgp.png)
