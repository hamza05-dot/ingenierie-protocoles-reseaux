# Routage, OSPF et BGP

**Matière** : Ingénierie des Protocoles Réseaux (Tek-Up, ING-4)
**Source** : cours de Hanen Bouhadda (fichier `Ingenierie_des_protocoles_reseaux-OSPF-BGP.md`)
**Périmètre** : partie 1 (généralités du routage, sections 1 à 11), partie 2 (**OSPF**, sections 12 à 24) et partie 3 (**BGP**, sections 25 à 34).

Légende : **[Cours]** = contenu des slides ; **[Ajout]** = explication complémentaire qui n'est pas dans les slides.

---

## Objectifs d'apprentissage

À la fin de ce chapitre, on doit savoir :

- expliquer le rôle d'un **routeur** et d'un **système autonome (AS)** ;
- décrire les deux étapes du routage : **détermination du chemin** et **commutation** ;
- définir la **métrique** et la **distance administrative (DA)**, et les distinguer ;
- lire un `show ip route` et la notation **[DA/Métrique]** ;
- expliquer le rôle de la **passerelle par défaut** ;
- décrire le fonctionnement d'un **protocole de routage dynamique** ;
- classer les protocoles : **IGP / EGP**, **vecteur de distance / états de liens** ;
- calculer un **coût OSPF** et décrire les **trois bases de données**, l'algorithme **SPF** et les **5 messages** ;
- décrire les **7 états d'une contiguïté** et la **synchronisation** des bases ;
- déterminer un **Router ID** et distinguer **ABR, BR, IR, ASBR** ;
- expliquer le rôle du **DR/BDR** et réaliser leur **élection**.
- expliquer le rôle de **BGP**, la différence **eBGP / iBGP**, le fonctionnement sur **TCP 179** et les **5 messages** ;
- expliquer la **non-transitivité d'iBGP**, le **full mesh** et les solutions (**route reflectors**, **confédérations**) ;
- décrire les **6 états** de l'automate BGP ;
- classer les **attributs** BGP (WM, WD, OT, ON) et distinguer **Local Preference** et **MED**.

---

## 1. Le routeur

**Définition [Cours]** : les routeurs **interconnectent les réseaux**. Un routeur relie un réseau à un autre, peut en connecter plusieurs, et possède **plusieurs interfaces, chacune sur un réseau IP différent**.

**Rôle [Cours]** : le routeur est responsable de la **transmission de paquets à travers différents réseaux**, et doit le faire **rapidement**. Des périphériques sur des réseaux différents **ne peuvent communiquer que si un routeur sait acheminer** les paquets entre ces réseaux.

```
 Bureau à domicile        Site central           Succursale
  192.168.1.0/24          10.0.0.0/24           172.16.0.0/24
        |                      |                     |
     [ R1 ]-----------------[ R2 ]----------------[ R3 ]
```

**[Ajout]** Routeur et commutateur (*switch*) sont différents : le switch relie des machines **d'un même réseau**, le routeur relie des **réseaux différents**.

---

## 2. Le système autonome (AS)

**Définition [Cours]** : un réseau IP, ou tout autre réseau, **contrôlé par un ou plusieurs opérateurs**, avec **une politique claire qui régit les décisions de routage**.

Dans la partie « Routage dynamique » [Cours] :
- un AS est un ensemble de réseaux gérés par **un administrateur commun**, partageant **une stratégie de routage commune** ;
- un AS est perçu **de l'extérieur comme une entité unique** ;
- un AS reçoit un **numéro d'identification unique (16 bits)**.

**Pourquoi « une seule entité » ?** [Cours, slide « Routage hiérarchique »] : chaque domaine est représenté et connu du reste du réseau par un nœud, le **routeur de bordure**.

**Erreur fréquente [Ajout]** : un AS se définit par son **administration et sa politique de routage**, pas par sa taille. Deux entreprises reliées entre elles restent **deux AS différents**.

---

## 3. Principe de base du routage

Le routage se résume en **deux étapes** [Cours] :

1. **Détermination du chemin** : la couche réseau utilise la **table de routage** pour déterminer le **meilleur chemin** vers le réseau de destination. La **métrique** mesure la qualité d'un chemin.
2. **Commutation** : le routeur **accepte un paquet** reçu sur une interface et le **retransmet par une autre interface**, celle qui représente le meilleur chemin.

```
              Interface 1          Interface 2
  Paquet ───────────────► [ ROUTEUR ] ───────────────► destination
               1) table de routage : meilleur chemin ?
               2) commutation : sortie par l'interface 2
```

**Attention** : ici, « commutation » est une **fonction du routeur**, pas le commutateur (switch).

---

## 4. La métrique

**Définition [Cours]** : mesure de la « distance » qui sépare un routeur d'un réseau de destination.

| Protocole | Ce que la métrique représente [Cours] |
|---|---|
| **RIP** | Le **nombre de sauts IP** |
| **OSPF** | Un **coût numérique** dépendant de la **bande passante** des liens franchis |
| Calcul plus complexe | Tient compte de la **charge**, du **délai**, du **MTU**, etc. |

- **EIGRP** (propriétaire Cisco) n'utilise **pas le MTU** dans sa métrique [Cours].
- Quand plusieurs chemins existent, le protocole préfère celui dont la **métrique est la plus faible** [Cours].
- Le coût OSPF est une valeur **cumulée** depuis le routeur jusqu'au réseau de destination [Cours, partie OSPF, détaillée plus tard].

---

## 5. La table de routage

Le routeur **examine l'adresse de destination**, **consulte sa table de routage**, puis envoie le paquet vers **l'interface indiquée** [Cours].

La table contient [Cours] :

| Type de route | Description |
|---|---|
| **Directement connectée** | Réseau branché sur une interface. Les **premières** à apparaître, **obligatoires**, présentes **seulement si l'interface est active**. |
| **Statique** | Écrite à la main par l'administrateur. |
| **Dynamique** | Apprise grâce à un protocole de routage. |

### La commande `show ip route`

```
R1# show ip route
Codes:
C - connected, S - static, I - IGRP, R - RIP, M - mobile, B - BGP
D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
...
Gateway of last resort is not set

C    192.168.1.0/24 is directly connected, FastEthernet0/0
C    192.168.2.0/24 is directly connected, Serial0/0/0
S    192.168.3.0/24 [1/0] via 192.168.2.2
```

| Élément | Signification |
|---|---|
| `C` | Réseau **connecté** à une interface |
| `S` | Route **statique** |
| `O`, `R`, `D`, `B` | Routes apprises par OSPF, RIP, EIGRP, BGP |
| `[1/0]` | **[DA/Métrique]** : DA = 1 (statique), métrique = 0 |
| `via 192.168.2.2` | Routeur suivant (*next hop*) |
| `Gateway of last resort is not set` | Aucune route par défaut configurée |

Fiche détaillée : [`ressources/commandes-reseau.md`](../../ressources/commandes-reseau.md).

**Exemple travaillé [Ajout]** : si `Serial0/0/0` tombe, **deux lignes** disparaissent de la table : `C 192.168.2.0/24` (interface connectée devenue inactive) et `S 192.168.3.0/24` (interface de sortie inactive). Une seule panne peut supprimer plusieurs lignes.

---

## 6. La distance administrative (DA)

**Principe [Cours]** : à chaque route sont associées **deux valeurs, [DA/Métrique]**.

- La **métrique** choisit la route la plus pertinente **parmi les chemins d'une même source**.
- La **DA** établit le **mode d'apprentissage préféré** : quelle **source** croire en premier.
- Valeur de **0 à 255** ; le routeur **privilégie la plus faible**. Elle indique la **fiabilité**.
- **DA = 255** : source non fiable, la route **n'est pas installée** dans la table.

| Origine de la route | DA |
|---|---|
| Connecté | **0** (confiance absolue) |
| Statique | **1** |
| Route récapitulative EIGRP | 5 |
| BGP externe | 20 |
| EIGRP interne | 90 |
| IGRP | 100 |
| OSPF | **110** |
| IS-IS | 115 |
| RIP | **120** |
| EIGRP externe | 170 |
| BGP interne | 200 |

### Les trois règles de choix

| Situation | Décision |
|---|---|
| Sources **différentes** | Garder la **DA la plus faible** |
| Même source, métriques **différentes** | Garder la **métrique la plus faible** |
| Même source, **même métrique** | Utiliser **les deux chemins de manière égale** [Cours] |

**Pourquoi DA = 0 pour une route connectée ?** Le routeur **voit lui-même** le réseau sur son interface : personne ne le lui a raconté, il n'y a aucun doute. Ce n'est **pas** parce que la métrique vaut 0.

**Erreurs fréquentes [Ajout]**
- Confondre les deux valeurs de `[DA/Métrique]` : la **première** est la DA.
- Croire que BGP a une seule DA : il y a **externe (20)** et **interne (200)**.
- Comparer des métriques de protocoles différents : on compare leurs **DA**.

---

## 7. La passerelle par défaut

Pour accéder au réseau, un périphérique a besoin de trois informations [Cours] :

| Paramètre | Rôle |
|---|---|
| **Adresse IP** | Identifie un hôte unique sur un réseau local |
| **Masque de sous-réseau** | Identifie le sous-réseau de l'hôte |
| **Passerelle par défaut** | Identifie le **routeur** auquel envoyer un paquet quand la destination **n'est pas sur le même sous-réseau** |

```
   PC 192.168.1.10/24 ──► [ Routeur 192.168.1.1 ] ──► autres réseaux
                          passerelle par défaut
```

**Exemples [Ajout]** avec le PC `192.168.1.10/24` :
- vers `192.168.1.25` : même sous-réseau, envoi **direct** ;
- vers `10.0.0.5` : sous-réseau différent, envoi à la **passerelle par défaut** ;
- sans passerelle configurée, le second envoi **échoue**.

**Erreur fréquente** : la passerelle n'est **pas** l'adresse de destination, c'est l'adresse du **routeur** qui va transmettre le paquet.

---

## 8. Les sources de la table de routage

| Source | Ajoutée quand [Cours] |
|---|---|
| Interfaces de liaisons locales | Lors de leur **configuration** |
| Interfaces connectées directement | Quand elles sont **configurées et actives** |
| Routes statiques | Quand elles sont **configurées manuellement** et que l'**interface de sortie est active** |
| Protocole de routage dynamique | Quand **EIGRP ou OSPF** est mis en œuvre et que les réseaux sont identifiés |

Le cours ne détaille pas davantage les « interfaces de liaisons locales ».

---

## 9. Le routage dynamique

### 9.1 Les 4 fonctions [Cours]

1. **Détection** des réseaux distants
2. **Actualisation** des informations de routage
3. **Choix** du meilleur chemin
4. **Capacité à trouver un nouveau chemin** si le chemin actuel n'est plus disponible

### 9.2 Les 3 composants [Cours]

| Composant | Rôle |
|---|---|
| **Messages** | Découvrir les routeurs voisins, échanger les informations de routage, gérer des informations précises sur le réseau |
| **Structures de données** | Tables ou bases de données, conservées en **RAM** |
| **Algorithme** | Décide de la **ligne de sortie** et du **nœud suivant** pour un paquet entrant |

La table de routage est une **structure de données** ; l'algorithme l'**utilise** pour décider.

### 9.3 Fonctionnement en 4 étapes [Cours]

1. Le routeur **envoie et reçoit des messages** de routage sur ses interfaces pour **découvrir** des réseaux distants.
2. Il **partage** ces informations avec les routeurs qui utilisent **le même protocole**.
3. Les routeurs **calculent** les meilleurs chemins.
4. Si la **topologie change**, le protocole peut l'**annoncer** aux autres pour définir un autre chemin.

**Statique contre dynamique [Ajout]** : le statique n'envoie aucun message (moins de charge), mais l'administrateur doit intervenir à chaque changement. Pour 2 routeurs et 2 réseaux qui ne changent jamais, le statique convient. Un routeur statique ne réalise **aucune** des 4 fonctions de 9.1 : il consulte pourtant sa table pour transmettre les paquets.

---

## 10. Routage hiérarchique et routeurs de bordure

**[Cours]** : chaque domaine est représenté par un **routeur de bordure**, qui supporte **à la fois un protocole intérieur et un protocole extérieur**. Chaque domaine est autonome et peut utiliser un protocole interne **différent**.

```
   AS-1 (EIGRP)           AS-2 (OSPF)            AS-3 (RIP)
  R1 -- R2 --[Rb]=====BGP=====[Rb]-- R3 -- R4 --[Rb]==BGP==
```

---

## 11. Classification des protocoles

### Axe 1 : où opère le protocole ?

| Famille | Rôle [Cours] | Exemples |
|---|---|---|
| **IGP** | Routage **à l'intérieur** d'un AS | RIP, EIGRP, OSPF, IS-IS |
| **EGP** | Routage **entre** AS | **BGP** (protocole officiel d'Internet) |

### Axe 2 : comment calcule-t-il ? (pour les IGP)

| | **Vecteur de distance** | **États de liens** |
|---|---|---|
| Exemples | RIP, IGRP, EIGRP | OSPF, IS-IS |
| Ce qu'on envoie | La **table de routage** aux voisins **immédiats** | L'**état de ses liaisons** (LSA) |
| Méthode | **Itérative** | **Non itérative** |
| Étapes | 1. transmet sa table ; 2. **fusionne** avec celles reçues ; 3. retransmet en cas de modification | 1. transmet l'état de ses liaisons ; 2. **retransmet** ce qu'il reçoit à ses **autres** voisins ; 3. **calcule** sa table |
| Résultat | Table construite par fusion | **Base de données** de la topologie, puis chemin le plus court |

```
Protocoles de routage dynamique
├── IGP
│   ├── Vecteur de distance : RIPv1 → RIPv2, IGRP → EIGRP
│   └── États de liens      : OSPF, IS-IS
└── EGP
    └── BGP
```

**Idée à retenir [Ajout]** :
- vecteur de distance : on reçoit des **résultats** de ses voisins (« bouche-à-oreille ») et on leur fait confiance ;
- états de liens : on reçoit des **faits bruts** retransmis tels quels et **chaque routeur calcule lui-même**.

**Scénario [Ajout]** : si un lien tombe, en états de liens, un LSA est envoyé **immédiatement** et chaque routeur recalcule seul. En vecteur de distance, le routeur voisin met à jour **sa** table puis l'envoie : les autres routeurs dépendent de ce qu'on leur envoie.

---

## Erreurs fréquentes et confusions

| Confusion | Correction |
|---|---|
| Commutation = switch | Ici, c'est la **fonction du routeur** qui fait sortir un paquet par une autre interface |
| Un AS = un gros réseau | Un AS = **administrateur et politique de routage** communs |
| Métrique et DA | Métrique : chemins **d'une même source**. DA : **sources** différentes |
| Première valeur de `[DA/Métrique]` | C'est la **DA**, pas un nombre de sauts |
| Table de routage = algorithme | Table = **structure de données** ; algorithme = **ce qui décide** |
| Vecteur de distance connaît toute la topologie | Il ne connaît que ce que ses **voisins** lui disent |
| EGP = un troisième type de calcul | C'est un **autre axe** : où opère le protocole |
| Une route connectée est toujours dans la table | Seulement si l'interface est **active** |

---

## Points à retenir pour l'examen

- 2 étapes du routage : **détermination du chemin**, **commutation**.
- **Métrique faible** = chemin préféré. RIP : sauts ; OSPF : bande passante.
- **DA** : connecté 0, statique 1, EIGRP interne 90, OSPF 110, RIP 120, BGP externe 20, BGP interne 200.
- 3 composants : **messages, structures de données, algorithme**.
- 4 fonctions : **détecter, actualiser, choisir, remplacer**.
- Vecteur de distance : RIP, IGRP, EIGRP. États de liens : OSPF, IS-IS. Entre AS : **BGP**.
- Même source et même métrique : **les deux chemins sont utilisés** de manière égale.

---

## Questions de révision

1. Citez les deux étapes du principe de base du routage.
2. Un routeur apprend le réseau X par RIP et par une route statique. Laquelle garde-t-il ?
3. Que signifie `[110/20]` ?
4. Un PC `192.168.1.10/24` envoie à `192.168.1.25`, puis à `10.0.0.5`. Quand utilise-t-il la passerelle ?
5. Quelle est la différence entre ce que transmet un routeur à vecteur de distance et à états de liens ?
6. Pourquoi un AS paraît-il comme une seule entité de l'extérieur ?
7. Dans quel composant d'un protocole range-t-on la table de routage ?
8. Deux routes OSPF vers un même réseau ont la même métrique. Que fait le routeur ?
9. Pourquoi une route connectée n'apparaît-elle pas si son interface est `down` ?
10. Quel protocole relie des AS différents, et quel routeur le supporte ?

### Réponses

1. **Détermination du chemin** (avec la table de routage et la métrique), puis **commutation**.
2. La **route statique** : DA 1 contre 120 pour RIP. Le routeur garde la DA la plus faible.
3. **DA = 110** (OSPF), **métrique = 20**.
4. Vers `192.168.1.25` : **non**, même sous-réseau, envoi direct. Vers `10.0.0.5` : **oui**, sous-réseau différent.
5. Vecteur de distance : sa **table de routage**. États de liens : l'**état de ses liaisons** (LSA), retransmis aux autres voisins, puis chaque routeur calcule.
6. Administrateur et politique de routage **communs**, **numéro d'AS unique**, et représentation par ses **routeurs de bordure**.
7. Dans les **structures de données** (conservées en RAM).
8. Il utilise **les deux chemins de manière égale**.
9. Parce que le routeur ne peut rien transmettre par une interface inactive : la règle du cours est « connectée **et active** ».
10. **BGP**, supporté par les **routeurs de bordure**.

---

## Résumé du chapitre

Un **routeur** relie des réseaux IP différents. Il transmet chaque paquet en deux étapes : il **détermine le chemin** grâce à sa **table de routage** (qui contient des routes **connectées, statiques et dynamiques**), puis il le **commute** vers une autre interface. Quand plusieurs routes existent, la **DA** départage les sources et la **métrique** départage les chemins d'une même source. Un hôte envoie à sa **passerelle par défaut** tout paquet destiné à un autre sous-réseau.

Le **routage dynamique** automatise la découverte, la mise à jour, le choix et le remplacement des chemins grâce à des **messages**, des **structures de données** et un **algorithme**. Les protocoles se classent en **IGP** (dans un AS) et **EGP** (entre AS, avec **BGP**), et, pour les IGP, en **vecteur de distance** (RIP, EIGRP) et **états de liens** (OSPF, IS-IS). Chaque AS est représenté par ses **routeurs de bordure**.

---

# Partie 2 : OSPF

## 12. Le protocole OSPF

**Carte d'identité [Cours]**

- Protocole de routage **à états de liens**.
- Routage **IGP** : interne à un **système autonome**.
- Routage **hiérarchisé** : un AS est découpé en **zones ou aires** (*areas*). Une aire est un ensemble de **réseaux contigus** qui se comporte comme **un réseau indépendant**.
- Métrique basée sur la **bande passante** : **Coût(lien) = BP(référence) / BP(lien)**, avec BP(référence) = **10⁸ bits/s** par défaut.
- Le coût d'une route est la **valeur cumulée** des coûts depuis le routeur jusqu'au réseau de destination.

**Fonctionnalités [Cours]** : *sans classe, efficace, convergence rapide, évolutif, sécurisé*. Le cours donne seulement ces cinq mots.

**Liens avec ce qu'on a vu [Ajout]** (mon rapprochement, pas une phrase du cours) :

| Fonctionnalité | Exemple tiré du cours |
|---|---|
| Sans classe | Un masque accompagne les adresses (champ *Network Mask* du Hello, routes en `/16`) |
| Efficace | DBD (liste abrégée), LSR (ce qui manque), mises à jour incrémentielles, DR |
| Convergence rapide | LSA envoyés immédiatement après un changement, chaque routeur recalcule seul |
| Évolutif | Découpage en aires |
| Sécurisé | Champs *AuType* et *Authentication* de l'en-tête OSPF |

**[Ajout]** OSPF = *Open Shortest Path First*.

---

## 13. Routage hiérarchique : les aires

**Problème d'un grand réseau [Cours]** : un *overhead* du trafic dû au transit des informations de routage, des calculs de route longs (CPU) et un besoin important de RAM.

**Solution [Cours]** : découper le réseau en **aires**, reliées par une **dorsale (backbone)**. Pour chaque aire :

- la table des liaisons (*Link State*) ne contient que **les liaisons de l'aire** ;
- le protocole d'**inondation s'arrête aux frontières** de l'aire ;
- les routeurs ne calculent que les **routes internes** de l'aire ;
- des *border routers* appartiennent à plusieurs aires (**aire et backbone** en général) et transmettent les **informations récapitulatives** des aires qu'ils relient.

```
                 Area 0 (Backbone)
                /                 \
           [ABR1]                 [ABR2]
             |                       |
          Area 1                  Area 2
```

**Règle des LSDB [Cours]** : les routeurs de zones différentes ont des LSDB **différentes** ; tous les routeurs d'une même zone ont la **même** LSDB.

**Erreur fréquente** [Ajout] : confondre **AS** (domaine administré par un seul administrateur) et **aire** (sous-ensemble d'un AS).

---

## 14. Le coût OSPF

**Formule [Cours]** : `Coût = 10⁸ / bande passante du lien (en bits/s)`

| Type d'interface | Bande passante (bits/s) | Coût |
|---|---|---|
| 10 Gigabit Ethernet | 10 000 000 000 | 1 |
| Gigabit Ethernet | 1 000 000 000 | 1 |
| Fast Ethernet | 100 000 000 | 1 |
| Ethernet | 10 000 000 | 10 |
| Série 1,544 Mbit/s | 1 544 000 | 64 |
| Série 128 kbit/s | 128 000 | 781 |
| Série 64 kbit/s | 64 000 | 1562 |

**Observations**

- Plus le lien est **rapide**, plus le coût est **faible**.
- **10 Gigabit, Gigabit et Fast Ethernet** ont le même coût (1) **à cause de la bande passante de référence par défaut** [Cours] : le calcul donne 1, 0,1 et 0,01.
- La bande passante de référence **peut être réglée** [Cours] pour mieux distinguer les liens rapides.
- Le coût d'une **route** est la **somme** des coûts des liens traversés. Exemple : Ethernet (10) + série 1,544 Mbit/s (64) = **74**.
- **Troncature** : la table du cours garde la **partie entière** (64,77 donne 64 ; 1562,5 donne 1562) [déduit de la table du cours]. Quand le résultat est inférieur à 1, on retient **1** [Ajout].

**Erreur fréquente** : penser qu'OSPF **compte les sauts**. Il **additionne les coûts** : un chemin à 3 liens rapides (3 × 1) peut coûter moins qu'un seul lien lent (64).

---

## 15. Composants d'OSPF : les trois bases de données et SPF

**Les trois bases [Cours]**

| Base | Aussi appelée | Contenu | Portée |
|---|---|---|---|
| **Contiguïté** | Table de voisinage | Routeurs voisins avec communication **bidirectionnelle** | **Unique** pour chaque routeur |
| **États de liens (LSDB)** | Table topologique | Informations sur **tous les autres routeurs** : la **carte** | **Identique** dans une même zone |
| **Réacheminement** | Table de routage | Routes **calculées** par un algorithme sur la LSDB | **Unique** pour chaque routeur |

Commandes : `show ip ospf neighbor`, `show ip ospf database`, `show ip route` (voir `ressources/commandes-reseau.md`).

**L'algorithme SPF de Dijkstra [Cours]**

- Basé sur le **coût cumulé** pour atteindre une destination.
- Il crée une **arborescence SPF** : le routeur se place **à la racine** et calcule le plus court chemin vers chaque nœud.
- Les meilleurs chemins sont insérés dans la base de réacheminement, d'où sort la table de routage.

**Exemple travaillé [Ajout]** (coût 10 sur chaque lien entre routeurs, 1 vers C) :

```
 R1 --10-- R2 --10-- R3 --1-- C
 |                   |
10                  10
 |                   |
 R4 --10-- R5 -------+
```

Arbre SPF de R1 : R2 (10), R4 (10), R3 (20 via R2), R5 (20 via R4), C (21).
Si le lien R1-R2 tombe : R4 (10), R5 (20), R3 (30), C (31) et R2 (40, via R3).

**Idées à retenir** : chaque routeur construit **son propre arbre**, avec **lui-même à la racine**, à partir de la **même LSDB**. C'est pourquoi la LSDB est identique et la table de routage unique.

**Précision [Ajout]** : la slide SPF dit que le routeur « crée la table topologique à l'aide des résultats SPF », alors que la slide précédente place la LSDB en **entrée** et la table de routage en **sortie**. J'ai suivi la seconde lecture ; à confirmer auprès de la professeure.

**LSA, LSU, LSDB : ne pas confondre [Ajout]**

| Terme | C'est... |
|---|---|
| **LSA** | **Une information** : l'état et le coût d'un lien |
| **LSU** | Le **paquet** qui transporte des LSA |
| **LSDB** | **La base** où l'on range tous les LSA : la carte |

---

## 16. Les 5 messages OSPF

| Message | Nom complet | Rôle [Cours] |
|---|---|---|
| **Hello** | Hello | Établir puis **maintenir la contiguïté** |
| **DBD** | Database Description | **Liste abrégée** de la LSDB de l'expéditeur ; contrôle la synchronisation |
| **LSR** | Link-State Request | **Demande plus d'informations** sur une entrée de la DBD |
| **LSU** | Link-State Update | **Répond aux LSR** et annonce de nouvelles informations ; contient des **LSA** (sept types) |
| **LSAck** | Link-State Acknowledgement | **Confirme la réception** d'un LSU |

**Précision [Cours, slide « Synchronisation »]** : chaque DBD doit lui aussi être **acquitté par un LSAck**.

**Ordre dans Loading** : **LSR**, puis **LSU**, puis **LSAck**. On ne peut pas répondre (LSU) avant qu'on ait demandé (LSR).

**Analogie [Ajout]** : Hello = « bonjour » ; DBD = la liste des titres ; LSR = « envoie-moi celui-là » ; LSU = le livre ; LSAck = « bien reçu ».

---

## 17. Conditions de contiguïté et paquet Hello

**Conditions [Cours]** : deux routeurs deviennent voisins **si et seulement si** ces trois paramètres sont identiques :

| Paramètre | Condition |
|---|---|
| Intervalle **Hello** | R1 = R2 |
| Intervalle **Dead** | R1 = R2 |
| **Type de réseau** | R1 = R2 |

**Les minuteurs [Cours]**

| Minuteur | Rôle |
|---|---|
| **Hello Time** | **Fréquence** d'envoi des Hello. Par défaut : **10 s** sur les segments à accès multiple et point à point, **30 s** sur les autres |
| **Dead Time** | Durée d'attente d'un Hello avant de déclarer le voisin **hors service** ; **réinitialisé** à chaque Hello reçu |

**[Ajout]** Un Hello qui arrive en retard mais avant la fin du Dead Time ne fait pas tomber le voisin, et ne change pas le Hello Time **configuré** : les routeurs comparent les valeurs **annoncées dans le paquet**.

**Le paquet Hello [Cours]**

- Paquet **de type 1**, envoyé **périodiquement** sur toutes les interfaces.
- Adresse de multidiffusion **224.0.0.5** (tous les routeurs OSPF IPv4) ; seuls les routeurs **OSPFv2** le traitent.
- Rôles : **découvrir** des voisins, **annoncer** les paramètres à accorder, **choisir le DR et le BDR** (réseaux à accès multiple Ethernet ; pas nécessaire sur les liens point à point).

| Partie | Champs |
|---|---|
| **En-tête OSPF** | Version, **Type = 1**, Packet Length, **Router ID**, **Area ID**, Checksum, AuType, Authentication |
| **Données Hello** | Network Mask, **Hello Interval**, Option, Router Priority, **Dead Interval**, Designated Router, Backup Designated Router, **List of Neighbor(s)** |

Quand un routeur reçoit un Hello dont le **Router ID n'est pas dans sa liste de voisins**, il **tente d'établir une contiguïté** avec l'expéditeur [Cours].

**Remarque** : la troisième condition (type de réseau) n'apparaît pas dans la liste des champs du Hello donnée par la slide.

---

## 18. Fonctionnement d'OSPF en 3 phases

1. **Échange de Hello** : si un voisin est présent, le routeur tente d'établir une **contiguïté** [Cours].
2. **Échange de LSA** : les LSA contiennent **l'état et le coût** de chaque lien **connecté directement** ; ils sont envoyés aux voisins contigus, qui les **diffusent immédiatement** à leurs autres voisins, jusqu'à ce que **tous les routeurs de la zone** aient **tous** les LSA [Cours].
3. **Arborescence SPF** : les meilleurs chemins sont insérés dans la **table de routage** [Cours].

```
 Phase 1            Phase 2               Phase 3
 Hello        →     échange des LSA   →   arbre SPF
 (voisins)          (LSDB identique)       (table de routage)
```

**Exemple de table calculée par R1 [Cours]**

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

## 19. Les 7 états d'une contiguïté

| N° | État | Description [Cours] | Illustration |
|---|---|---|---|
| 1 | **Down** | Aucun Hello reçu ; le routeur envoie des Hello | Aucun paquet |
| 2 | **Init** | Hello reçus du voisin, avec l'ID du routeur expéditeur | R1 envoie un Hello : `Router ID 1.1.1.1`, `Neighbor(s) RID: Null` |
| 3 | **Two-Way** | Communication **bidirectionnelle** ; choix du DR et du BDR sur accès multiple | R2 répond avec `Neighbor(s) RID: [1.1.1.1]` |
| 4 | **ExStart** | Sur les réseaux point à point, les routeurs décident **qui initie** l'échange de DBD et le **numéro de séquence** initial | « I'll be the master » / « No, I'll be the master » |
| 5 | **Exchange** | Échange de **DBD**. Si d'autres informations sont nécessaires : Loading, sinon **Full** | DBD dans les deux sens |
| 6 | **Loading** | **LSR et LSU** pour les informations supplémentaires ; routes traitées par **SPF** | LSR, LSU, LSAck |
| 7 | **Full** | LSDB **entièrement synchronisée** (*Fully Adjacent Neighbors*) | Fully Adjacent Neighbors |

```
 Exchange  : DBD
     |
     |-- il manque des infos ? --oui--> Loading : LSR + LSU  --> Full
     |
     `-- non ------------------------------------------------> Full
```

**À retenir** : Down, Init, Two-Way = **se connaître** ; ExStart, Exchange, Loading = **se synchroniser** ; Full = **prêts**. Loading est **facultatif**.

**Erreur fréquente** : *Full* veut dire que la LSDB est **synchronisée** avec ce voisin, pas que le routeur a déjà toutes les routes de sa table de routage.

---

## 20. L'identifiant du routeur (Router ID)

Un Router ID est **une adresse IP**, choisie selon cet ordre de priorité [Cours] :

1. l'adresse configurée avec la commande **`router-id`** ;
2. sinon, l'adresse la plus élevée parmi les interfaces de **bouclage (loopback)** ;
3. sinon, l'adresse **active la plus élevée** parmi les **interfaces physiques**.

Vérification : `show ip protocols`, ligne `Router ID`.

**Exemple [Ajout]** : Loopback0 = 1.1.1.1, interfaces physiques 192.168.10.5 et 10.0.0.1. Sans `router-id` configuré : **1.1.1.1** (règle 2), même si 192.168.10.5 est plus grande.

**Erreur fréquente** : « la plus élevée » ne vaut qu'**à l'intérieur d'une même règle**. Une loopback passe avant les interfaces physiques.

---

## 21. Classification des routeurs OSPF

| Type | Nom | Définition [Cours] |
|---|---|---|
| **ABR** | *Area Border Router* (inter-zones) | Appartient à **plusieurs aires** ; maintient **une base de topologie par aire** |
| **BR** | *Backbone Router* (intra-zone fédérateur) | Routeur de l'**area 0** |
| **IR** | *Internal Router* (intra-zone interne) | Routeur **interne à une zone** |
| **ASBR** | *Autonomous System Boundary Router* | Routeur **frontière de l'AS**, apprend les routes **extérieures** (par EGP, BGP...) |

**Area 0** : la **dorsale (backbone)**. Les aires sont reliées par elle, et les ABR sont en général **entre une aire et la dorsale** [Cours].

**Mémo [Ajout]** : **A**rea (ABR) contre **AS** (ASBR). Un pays (l'AS) découpé en régions (aires) : IR = habitant d'une région, ABR = poste-frontière entre régions, BR = routeur de la capitale, ASBR = poste-frontière du pays.

**Question non tranchée par le cours** : un même routeur peut-il être ABR et BR à la fois ? À demander à la professeure.

---

## 22. Synchronisation des bases de données

Processus **en trois étapes** [Cours] :

1. **Décider du premier routeur** : le routeur avec l'**ID de routeur le plus élevé** envoie son DBD en premier.
2. **DBD Exchange** : autant que nécessaire ; l'autre routeur **acquitte chaque DBD par un LSAck**.
3. **Envoyer un LSR** : chaque routeur compare les informations DBD avec sa LSDB locale ; si le DBD contient des informations **plus récentes**, il passe à **Loading**.

Quand tous les LSR sont satisfaits : état **Full**. Les **LSU** sont ensuite envoyés :

- en cas de **modification** détectée (mises à jour **incrémentielles**) ;
- **toutes les 30 minutes**.

---

## 23. Le DR et le BDR

**Pourquoi un DR ? [Cours]** Les réseaux à accès multiple posent deux problèmes pour l'inondation des LSA :

1. **trop de contiguïtés** : un réseau Ethernet peut relier plusieurs routeurs ; une contiguïté avec chacun donnerait un nombre excessif de LSA ;
2. **diffusion massive de LSA** à chaque initialisation ou changement de topologie.

**Formule [Cours]** : nombre de contiguïtés = **n (n − 1) / 2**.

| Routeurs (n) | Contiguïtés |
|---|---|
| 2 | 1 |
| 5 | **10** |
| 6 | 15 |
| 8 | 28 |

**Les rôles [Cours]**

| Rôle | Description |
|---|---|
| **DR** | **Point de collecte et de distribution** des LSA |
| **BDR** | **Remplaçant** du DR en cas de panne |
| **DROTHER** | Tous les autres routeurs (ni DR ni BDR) |

Le DR sert **uniquement pour la diffusion des LSA** ; pour tous les autres paquets, le routeur utilise **le meilleur saut suivant de la table de routage** [Cours]. La slide ne précise pas le sort des Hello, DBD, LSR et LSAck sur un segment à accès multiple.

**Sélection [Cours]**

1. **DR** : priorité d'interface OSPF la **plus élevée** ; **BDR** : la **deuxième** plus élevée.
2. La priorité est un nombre de **0 à 255** ; un routeur de **priorité 0 ne peut pas devenir DR**.
3. En cas d'**égalité** de priorité, le routeur avec l'**ID le plus élevé** est DR, le deuxième est BDR.

**Exemple travaillé [Ajout]** :

| Routeur | Priorité | ID | Résultat |
|---|---|---|---|
| 1 | 20 | 1.1.1.1 | **BDR** (égalité de priorité avec le 2, ID plus petit) |
| 2 | 20 | 9.9.9.9 | **DR** |
| 3 | 10 | 5.5.5.5 | DROTHER |
| 4 | 0 | 8.8.8.8 | DROTHER (ne peut pas être DR) |

**Hors cours [Ajout]** : dans le standard OSPF, la priorité par défaut vaut 1 et un DR déjà élu n'est pas remplacé par un nouveau routeur de priorité plus élevée. À ne pas citer comme venant de la professeure.

**Erreur fréquente** : choisir le DR par le Router ID. L'**ID n'intervient qu'en cas d'égalité de priorité**. Le DR ne transporte **pas** le trafic de données.

---

## 24. Commandes OSPF

Voir la fiche détaillée : [`ressources/commandes-reseau.md`](../../ressources/commandes-reseau.md).

| Commande | Rôle |
|---|---|
| `show ip protocols` | Protocole actif, **Router ID** |
| `show ip ospf neighbor` | **Table de voisinage** |
| `show ip ospf database` | **LSDB** (carte) |
| `show ip route` | **Table de routage** |
| `router-id` | Fixe le Router ID manuellement |

---

## Erreurs fréquentes et confusions (OSPF)

| Confusion | Correction |
|---|---|
| OSPF compte les sauts | Il **additionne les coûts** (bande passante) |
| Gigabit coûte moins que Fast Ethernet | Même coût (1) avec la référence par défaut |
| LSA = LSU = LSDB | LSA = information ; LSU = paquet ; LSDB = base |
| La table de routage est identique dans une aire | La **LSDB** l'est ; la table de routage est **unique** |
| Un seul paramètre suffit pour être voisins | Il faut **les trois** : Hello, Dead, type de réseau |
| Down = voisin en panne | Down est aussi l'**état de départ** |
| Full = routes calculées | Full = LSDB **synchronisée** |
| Le DR transporte les données | Le DR gère les **LSA** seulement |
| Le DR est choisi par l'ID | D'abord la **priorité**, puis l'**ID** en cas d'égalité |
| ABR = ASBR | ABR : entre aires ; ASBR : frontière de l'**AS** |
| Priorité 0 = priorité la plus forte | **0 = ne peut pas être DR** |

---

## Points à retenir pour l'examen (OSPF)

- OSPF = **IGP**, **états de liens**, **hiérarchisé en aires** ; 5 fonctionnalités : **sans classe, efficace, convergence rapide, évolutif, sécurisé**.
- Coût = **10⁸ / BP du lien** ; coût d'une route = **somme** ; Gigabit = Fast Ethernet = **1**.
- **3 bases** : contiguïté, LSDB, réacheminement ; **SPF de Dijkstra**, routeur à la **racine**.
- **5 messages** : Hello, DBD, LSR, LSU, LSAck ; Loading : **LSR, puis LSU, puis LSAck**.
- Voisins : **Hello, Dead, type de réseau** identiques ; Hello **10 s** (accès multiple et point à point) ou **30 s** ; Hello envoyé à **224.0.0.5**.
- **7 états** : Down, Init, Two-Way, ExStart, Exchange, Loading, Full.
- **Router ID** : `router-id`, puis loopback la plus élevée, puis interface physique active la plus élevée.
- **ABR, BR, IR, ASBR** ; **area 0 = dorsale**.
- Synchronisation : **ID le plus élevé** envoie son DBD en premier ; LSU à **chaque modification** et **toutes les 30 minutes**.
- DR : **n(n − 1)/2** ; DR, BDR, DROTHER ; priorité puis ID ; **priorité 0 = jamais DR**.

---

## Questions de révision (OSPF)

1. OSPF est-il un IGP ou un EGP, à vecteur de distance ou à états de liens ?
2. Quelle est la formule du coût OSPF, et quelle est la bande passante de référence par défaut ?
3. Quel est le coût d'une route qui traverse un Ethernet (10 Mbit/s) puis une liaison série à 1,544 Mbit/s ?
4. Pourquoi Fast Ethernet et Gigabit Ethernet ont-ils le même coût par défaut ?
5. Quelles sont les trois bases de données d'OSPF, et laquelle est identique dans une aire ?
6. Où se place le routeur dans l'arborescence SPF ?
7. Quels sont les cinq messages OSPF, et dans quel ordre apparaissent LSR, LSU et LSAck à l'état Loading ?
8. Quelles trois conditions pour que deux routeurs deviennent voisins ?
9. Quels sont les sept états d'une contiguïté, dans l'ordre ?
10. Un routeur a Loopback0 = 10.1.1.1 et des interfaces physiques 192.168.1.1 et 172.16.0.1, sans `router-id`. Quel est son Router ID ?
11. Quelle est la différence entre un ABR et un ASBR ?
12. Combien de contiguïtés faut-il pour 6 routeurs sans DR ?
13. Un routeur de priorité 0 peut-il devenir DR ?
14. Sur un segment : R1 (priorité 5, ID 3.3.3.3), R2 (priorité 5, ID 1.1.1.1), R3 (priorité 100, ID 2.2.2.2). Qui est DR, qui est BDR ?

### Réponses

1. **IGP**, à **états de liens**.
2. **Coût = BP(référence) / BP(lien)**, BP(référence) = **10⁸ bits/s**.
3. **10 + 64 = 74**.
4. Parce que, avec la **bande passante de référence par défaut**, le calcul donne 1, 0,1 et 0,01 ; OSPF ne distingue pas ces liens. On peut régler la référence.
5. **Contiguïté** (voisinage), **LSDB** (états de liens), **réacheminement** (table de routage). La **LSDB** est identique dans une même aire.
6. **À la racine**.
7. Hello, DBD, LSR, LSU, LSAck. À Loading : **LSR**, puis **LSU**, puis **LSAck**.
8. Même **intervalle Hello**, même **intervalle Dead**, même **type de réseau**.
9. Down, Init, Two-Way, ExStart, Exchange, Loading, Full.
10. **10.1.1.1** : la loopback passe avant les interfaces physiques.
11. **ABR** : entre aires (plusieurs aires, une LSDB par aire). **ASBR** : frontière de l'AS, apprend des routes extérieures.
12. 6 × 5 / 2 = **15**.
13. **Non**.
14. **R3 = DR** (priorité 100). **BDR** : parmi R1 et R2 (priorité 5), égalité : l'ID le plus élevé gagne, donc **R1 (3.3.3.3) = BDR**.

---

## Résumé de la partie OSPF

OSPF est un protocole **IGP à états de liens**, **hiérarchisé en aires** reliées par la **dorsale (area 0)**. Sa métrique est un **coût** basé sur la **bande passante** (10⁸ / BP), additionné le long de la route. Les routeurs découvrent leurs voisins par des **Hello**, passent par les **7 états** jusqu'à **Full**, échangent des **LSA** (via **LSU**) pour construire une **LSDB identique dans l'aire**, puis calculent leurs routes avec l'algorithme **SPF** en se plaçant à la **racine** de l'arbre. Sur les réseaux à accès multiple, un **DR** (et un **BDR**) limite le nombre de contiguïtés et d'inondations ; il est choisi par **priorité**, puis par **Router ID**. Les routeurs se classent en **IR, ABR, BR et ASBR** selon leur position.

---

# Partie 3 : BGP

## 25. Les réseaux BGP

**Définition [Cours]** : **BGP** (*Border Gateway Protocol*) est le protocole de routage qui échange les informations de routage **entre différents réseaux (AS)**. C'est **toujours** le protocole de choix **entre FAI** et il est largement utilisé pour le **backbone Internet**.

**Points du cours** :

- le **système autonome (AS)** est la **pierre angulaire** de BGP : son **numéro unique** identifie un réseau qui a une politique de routage commune ;
- BGP est conçu pour de **grands volumes** de routes et offre des possibilités étendues de **choix de la meilleure route** ;
- l'extension **MP-BGP** (*Multiprotocol BGP*) permet d'échanger aussi des routes **IPv6** ;
- deux versions : **iBGP** (*Interior*, à l'intérieur d'un AS) et **eBGP** (*Exterior*, entre deux AS).

**Pourquoi pas OSPF entre AS ? [Ajout]** OSPF est un IGP : tous les routeurs partagent la **topologie complète** (LSDB). Entre deux organisations, personne ne veut exposer sa topologie interne. Avec BGP, un AS annonce seulement **les réseaux qu'il sait joindre** (préfixes) et **choisit ce qu'il annonce et ce qu'il accepte** (politique de routage).

---

## 26. Utilisation de BGP

**[Cours]**

- BGP sert surtout **entre opérateurs et FAI**.
- Un utilisateur final avec **un seul FAI** n'a **pas besoin de BGP** : une **route par défaut** suffit.
- Une entreprise connectée à **plusieurs FAI** (*multi-homing*) peut obtenir **son propre numéro d'AS** et ouvrir une **session BGP avec chaque fournisseur** (redondance).

| Situation | Solution |
|---|---|
| 1 seul FAI | **Route par défaut** |
| Plusieurs FAI (*multi-homing*) | **BGP** + **numéro d'AS propre** |

---

## 27. Fonctionnement : voisins et TCP 179

**[Cours]**

- Les voisins BGP (*neighbors* / *peers*) sont **configurés explicitement** sur **les deux** routeurs. Il n'y a **pas de découverte automatique** (contrairement aux Hello d'OSPF).
- Ils communiquent par une **session TCP sur le port 179**, initiée par l'un des deux routeurs.
- BGP est le **seul protocole de routage qui utilise TCP**.
- **Pourquoi TCP ?** Connexion **fiable**, **contrôle d'erreurs**, **contrôle de flux**, **retransmission** des données perdues. BGP n'a donc pas à gérer lui-même la retransmission.

**[Ajout]** OSPF fonctionne directement sur IP et RIP utilise UDP.

---

## 28. eBGP et iBGP

| | **eBGP** (external) | **iBGP** (internal) |
|---|---|---|
| Entre | **AS différents** | Routeurs du **même AS** |
| Liaison | Point à point ou réseau local | Dans l'AS |
| Si le lien physique tombe | La **session tombe**, les préfixes appris sont **retirés** de la table | La session **reste active** s'il existe un **lien alternatif** et un **IGP** (ex. OSPF) |

![AS 10, AS 20 et AS 30 : sessions e-BGP et i-BGP](figures/p50-messages-bgp-topologie.png)

**Sur la figure [Cours]** : A–B et D–E sont des sessions **eBGP** (traits pleins) ; B–D, B–C et C–D sont des sessions **iBGP** (pointillés) dans l'AS 20. Les deux routeurs gris sont des **routeurs non-BGP** : ils n'ont aucune session BGP.

**Précisions [Ajout]**

- **BGP ne remplace pas l'IGP**. Dans l'AS 20, **tous** les routeurs font tourner l'IGP (OSPF) ; les routeurs bleus font **en plus** BGP. L'IGP porte les routes **internes** et permet aux voisins iBGP de se joindre ; iBGP porte les routes **externes** apprises par eBGP.
- La slide ne dit pas pourquoi C est un routeur BGP alors que les deux autres routeurs du milieu ne le sont pas. La règle à retenir : **tout routeur BGP de l'AS doit être dans le full mesh iBGP**.

---

## 29. Les messages BGP

| Message | Rôle [Cours] |
|---|---|
| **OPEN** | Envoyé **dès que la connexion TCP est établie** ; échange les **numéros d'AS** et **négocie les capacités** de chaque pair |
| **KEEPALIVE** | Maintient la session ouverte ; envoyé toutes les **30 secondes** par défaut |
| **UPDATE** | **Annonce** de nouvelles routes ou **retrait** de routes |
| **NOTIFICATION** | **Fin de session** suite à une **erreur** |
| **ROUTE-REFRESH** | Demande de **réannoncer des préfixes** après une modification de la politique de filtrage ; la capacité est **négociée dans l'OPEN** |

**Temporisations [Cours]**

- **3 KEEPALIVE consécutifs manqués** : le routeur est considéré en panne.
- **90 secondes** sans UPDATE ni KEEPALIVE reçu : la session est **fermée** (3 × 30 = 90).

**[Ajout]** Dans le standard, les 90 s sont un *hold time* négocié dans l'OPEN.

---

## 30. iBGP : non-transitivité et full mesh

**Règle [Cours]** : une route **reçue par iBGP n'est pas transmise aux autres voisins iBGP** (iBGP n'est **pas transitif**).

**Conséquence [Cours]** : tous les routeurs BGP d'un AS doivent avoir une **session directe entre eux** : c'est le **full mesh** (maillage complet).

**Problème d'échelle [Cours]** : le nombre de sessions croît **comme le carré** du nombre de routeurs. **Formule [Ajout]** : **n (n − 1) / 2**.

| Routeurs BGP (n) | Sessions iBGP |
|---|---|
| 3 | 3 |
| 4 | 6 |
| 8 | **28** |
| 100 | 4950 |

```text
outside ──eBGP── R1 ──iBGP── R2 ──iBGP── R3
R1 → R2 : possible          R2 → R3 : NON (route reçue par iBGP)
Solution : session directe R1 ── R3 (full mesh)
```

**Ce qu'une route apprise peut devenir [Ajout]** (la slide ne donne que la règle iBGP → iBGP) :

| Route apprise par... | Envoyée aux voisins iBGP ? | Envoyée aux voisins eBGP ? |
|---|---|---|
| **eBGP** | Oui | Oui |
| **iBGP** | **Non** | Oui |

C'est ainsi que, sur la figure, B apprend les routes de l'AS 10 par eBGP, les envoie à D par iBGP, et D peut les annoncer à E (AS 30) par eBGP.

**Deux solutions [Cours]** : les **route reflectors** et les **confédérations**.

---

## 31. Route reflectors et confédérations

![AS 100 avec sous-AS 65050 et 65100, route reflectors (RR), iBGP et eBGP](figures/p53-route-reflectors.png)

**Route reflectors (RR) [Cours]**

- Extension du protocole qui **réduit le nombre de connexions** dans un AS.
- **Un seul** routeur (ou **deux** pour la redondance) ouvre des sessions avec tous les autres routeurs de son groupe.
- Les autres routeurs (**clients**) n'ont besoin de se connecter **qu'à lui**.

**Exemple chiffré [Ajout]** : 8 routeurs en full mesh = 28 sessions ; avec 1 RR et 7 clients = **7 sessions**. Le RR **réfléchit** (retransmet) les routes entre ses clients : il **brise la règle de non-transitivité**.

**Confédérations [Cours]**

- Utilisées dans les **très grands réseaux** : l'AS est **subdivisé en petits AS internes** (sous-AS ; sur la figure, 65050 et 65100 dans l'AS 100).
- Dans un sous-AS, on utilise **iBGP** ; **eBGP est utilisé entre les confédérations**.
- Elles peuvent être utilisées **avec** les route reflectors.
- Elles sont **masquées** quand le préfixe est annoncé **en dehors** de l'AS principal.
- Objectifs : **moins de sessions BGP** et **administration facilitée**.

| | Route reflector | Confédération |
|---|---|---|
| Principe | Un routeur central, des **clients** | L'AS est **découpé en sous-AS** |
| Visible de l'extérieur | Oui, un seul AS | Non, **masquée** |

---

## 32. L'automate à états finis

**[Cours]** Chaque routeur implémente un **automate fini** de **6 états** et **13 événements**. Les états : **Idle, Connect, Active, OpenSent, OpenConfirm, Established**.

![Automate à états finis de BGP](figures/p59-automate-bgp.png)

| État | Comportement [Cours] | Suite |
|---|---|---|
| **Idle** | **Refuse** les connexions, n'alloue **aucune ressource**. À l'événement de démarrage : initialise les ressources, lance une connexion vers les voisins configurés, écoute sur le **port TCP 179** | → **Connect** ; erreur → **Idle** |
| **Connect** | Attend l'établissement de la **connexion TCP**, puis envoie **OPEN** | → **OpenSent** ; erreur : attend un délai, continue d'écouter sur le 179 → **Active** |
| **Active** | **Tente d'établir** la connexion TCP | Réussite : envoie OPEN (voir **Incohérence** ci-dessous) ; autre événement → **Idle** |
| **OpenSent** | OPEN envoyé, **attend l'OPEN du voisin** | Pas d'erreur : envoie **KEEPALIVE** → **OpenConfirm** ; sinon **NOTIFICATION** → **Idle** |
| **OpenConfirm** | Attend un **KEEPALIVE** | KEEPALIVE → **Established** ; NOTIFICATION reçue → **Idle** |
| **Established** | Session établie : échange **UPDATE** et **KEEPALIVE** | NOTIFICATION → **Idle** |

**Chemin normal** : Idle → Connect → OpenSent → OpenConfirm → Established. **Active** est l'état de **nouvelle tentative** quand Connect échoue.

**Incohérence dans le cours** : le **texte** de la slide dit que, dans Active, la réussite envoie OPEN et mène à **Connect**, mais la **figure (p59)** montre une flèche **Active → OpenSent** (message OPEN). **[Ajout]** Le standard BGP correspond à la figure. À clarifier avec la professeure.

**Mémo [Ajout]** : Idle = éteint ; Connect/Active = je cherche à obtenir TCP ; OpenSent = j'ai envoyé mon OPEN ; OpenConfirm = j'ai reçu ton OPEN, j'attends ton KEEPALIVE ; Established = les routes circulent.

---

## 33. Les attributs BGP

**Principe [Cours]** : chaque **préfixe** est associé à des **attributs** qui permettent de **choisir la meilleure route** selon la politique de l'AS.

**Les 4 catégories [Cours]**

| Catégorie | Pris en charge ? | Propagé ? |
|---|---|---|
| **Well-Known Mandatory (WM)** | Obligatoire | **Oui** |
| **Well-Known Discretionary (WD)** | Obligatoire | **Optionnel** |
| **Optional Transitive (OT)** | Pas forcément | **Oui** |
| **Optional Nontransitive (ON)** | Pas forcément | **Non**, peut être ignoré |

**Les attributs [Cours]**

| Attribut | Type | Description |
|---|---|---|
| **Next Hop** | WM | Adresse IP du **voisin eBGP** |
| **AS Path** | WM | **Liste ordonnée des AS** traversés |
| **Origin** | WM | Origine de la route : **IGP, EGP ou Incomplete** |
| **Local Preference** | WD | Métrique pour les **routeurs internes**, afin de préférer certaines routes **externes** |
| **Atomic Aggregate** | WD | Liste des AS supprimés après une **agrégation** |
| **Aggregator** | OT | Identifiant et AS du routeur qui a fait l'agrégation |
| **Community** | OT | **Marquage** de route |
| **Cluster ID** | ON | **Cluster** d'origine |
| **MED** | ON | Métrique pour les **routeurs externes**, afin de préférer certaines routes **internes** |
| **Originator ID** | ON | Identifiant du **route reflector** |

**Local Preference ou MED ? [Ajout]**

| | Local Preference | MED |
|---|---|---|
| Qui décide | **Mon** AS, pour lui-même | Je **suggère** à l'AS voisin |
| Concerne | Quelle **sortie** j'utilise (trafic sortant) | Quelle **entrée** le voisin utilise pour me joindre (trafic entrant) |
| Reste | Dans mon AS | Envoyé au voisin |

Dans le standard, la **Local Preference la plus haute** gagne et le **MED le plus bas** gagne. Autre rôle de l'**AS Path** : si un routeur voit **son propre numéro d'AS** dans le chemin, il **rejette** la route (détection de boucle). Ces deux points ne sont **pas dans les slides**.

**Mémo** : **WM** = Next Hop, AS Path, Origin ; **WD** = Local Preference, Atomic Aggregate ; **OT** = Aggregator, Community ; **ON** = Cluster ID, MED, Originator ID.

---

## 34. Les limitations de BGP

**[Cours]**

- **Pas d'équilibrage de charge** entre plusieurs liens, et **pas de prise en compte de la congestion**.
- Avec plusieurs fournisseurs de transit, certains liens peuvent être **congestionnés** et d'autres **peu utilisés**.
- Un AS a **peu d'influence** sur les décisions des autres AS et **pas de contrôle fin du trafic entrant**.

**Récapitulatif IGP / EGP [Cours]** : **IGP** (RIP, EIGRP, OSPF, IS-IS) = à l'**intérieur** d'un AS ; **EGP** = **entre** AS, c'est le protocole officiel d'Internet (**BGP**).

**Commandes BGP** : le cours ne présente **aucune commande BGP**. Je n'en ai donc pas ajouté à [`ressources/commandes-reseau.md`](../../ressources/commandes-reseau.md).

---

## Erreurs fréquentes et confusions (BGP)

| Confusion | Correction |
|---|---|
| BGP = un OSPF plus grand | BGP applique des **politiques** (attributs) entre AS ; OSPF calcule le plus court chemin dans **un** AS |
| BGP remplace l'IGP dans l'AS | L'**IGP continue** de tourner ; iBGP transporte les routes **externes** |
| Un seul FAI : il faut BGP | **Route par défaut** suffit ; BGP pour le **multi-homing** |
| Les voisins BGP se découvrent seuls | Ils sont **configurés à la main sur les deux routeurs** |
| eBGP = Internet, iBGP = réseau local | La différence est **même AS ou AS différents** |
| iBGP retransmet à tous les voisins iBGP | **Non** : règle de non-transitivité, d'où le **full mesh** |
| Route reflector = confédération | RR : routeur central + clients ; confédération : AS découpé en **sous-AS** |
| KEEPALIVE annonce des routes | **UPDATE** annonce/retire des routes ; KEEPALIVE prouve que le routeur est vivant |
| NOTIFICATION est un message normal | Il signale une **erreur** et **ferme** la session (retour à **Idle**) |
| Local Preference = MED | **LP** : ma sortie (interne) ; **MED** : suggestion d'entrée à un voisin |
| Active fait partie du chemin normal | Active est l'état de **nouvelle tentative TCP** |

---

## Points à retenir pour l'examen (BGP)

- BGP = **EGP** entre AS, **backbone Internet** et FAI ; **MP-BGP** pour IPv6 ; **un seul FAI → route par défaut**, **multi-homing → BGP + AS propre**.
- Voisins **configurés manuellement** ; **TCP port 179** ; **seul** protocole de routage sur TCP (fiabilité, erreurs, flux, retransmission).
- **eBGP** (AS différents) ; **iBGP** (même AS, survit à une coupure de lien s'il y a un IGP).
- **5 messages** : OPEN, KEEPALIVE (30 s), UPDATE, NOTIFICATION, ROUTE-REFRESH ; **90 s** sans UPDATE/KEEPALIVE = session fermée.
- iBGP **non transitif** → **full mesh** : **n(n − 1)/2** ; solutions : **route reflectors** et **confédérations**.
- **6 états** : Idle, Connect, Active, OpenSent, OpenConfirm, Established ; **13 événements**.
- **4 catégories** d'attributs (WM, WD, OT, ON) ; WM = **Next Hop, AS Path, Origin**.
- **Limitations** : pas d'équilibrage de charge, pas de gestion de la congestion, peu de contrôle du trafic entrant.

---

## Questions de révision (BGP)

1. BGP est-il un IGP ou un EGP ? Qui l'utilise principalement ?
2. Une entreprise a un seul FAI. A-t-elle besoin de BGP ? Et si elle en a deux ?
3. Comment deux routeurs deviennent-ils voisins BGP, et sur quel port communiquent-ils ?
4. Pourquoi BGP utilise-t-il TCP ?
5. Quelle est la différence entre eBGP et iBGP ?
6. Citez les 5 messages BGP. Lequel annonce les routes ?
7. Que se passe-t-il après 90 secondes sans UPDATE ni KEEPALIVE ?
8. Que signifie « iBGP n'est pas transitif » et quelle en est la conséquence ?
9. Combien de sessions iBGP pour 8 routeurs en full mesh ? Et avec 1 route reflector et 7 clients ?
10. Quelle est la différence entre un route reflector et une confédération ?
11. Donnez, dans l'ordre, les états d'une session BGP qui réussit.
12. Dans quel état le routeur attend-il le KEEPALIVE du voisin ? Où va-t-il s'il reçoit une NOTIFICATION ?
13. Citez les trois attributs Well-Known Mandatory.
14. Différence entre Local Preference et MED ? Lequel choisir pour que tous vos routeurs sortent par le FAI A ?
15. Citez deux limitations de BGP.

### Réponses

1. **EGP**, utilisé entre **opérateurs et FAI** (backbone Internet).
2. Un FAI : **non**, une **route par défaut** suffit. Deux FAI : **oui** (*multi-homing*), avec **son propre numéro d'AS**.
3. Ils sont **configurés explicitement** sur les deux routeurs ; **TCP port 179**.
4. TCP fournit **fiabilité, contrôle d'erreurs, contrôle de flux et retransmission** ; BGP n'a pas à les gérer.
5. **eBGP** : entre AS différents ; **iBGP** : dans le même AS.
6. OPEN, KEEPALIVE, UPDATE, NOTIFICATION, ROUTE-REFRESH ; **UPDATE** annonce (et retire) les routes.
7. La **session est fermée**.
8. Une route reçue par iBGP n'est **pas retransmise** aux autres voisins iBGP ; il faut donc un **full mesh**.
9. 8 × 7 / 2 = **28** ; avec RR : **7**.
10. **RR** : un routeur central avec des clients qui ne se connectent qu'à lui ; **confédération** : l'AS est découpé en **sous-AS**, masqués vers l'extérieur.
11. Idle, Connect, OpenSent, OpenConfirm, Established.
12. **OpenConfirm** ; **Idle**.
13. **Next Hop, AS Path, Origin**.
14. **LP** : choix de **ma** sortie, interne ; **MED** : suggestion à l'AS voisin pour l'entrée. Ici : **Local Preference**.
15. Par exemple : **pas d'équilibrage de charge** ; **pas de prise en compte de la congestion** ; **peu de contrôle du trafic entrant**.

---

## Résumé de la partie BGP

**BGP** est le **protocole EGP** d'Internet : il échange des routes **entre AS**, surtout entre **FAI**. Les voisins sont **configurés manuellement** et dialoguent par **TCP (port 179)**, ce qui évite à BGP de gérer la retransmission. **eBGP** relie des AS différents, **iBGP** des routeurs du même AS, en s'appuyant sur l'**IGP**. Cinq messages (**OPEN, KEEPALIVE, UPDATE, NOTIFICATION, ROUTE-REFRESH**) pilotent la session, décrite par un **automate de 6 états** jusqu'à **Established**. Comme iBGP **n'est pas transitif**, il faut un **full mesh**, dont le coût **n(n − 1)/2** est réduit par les **route reflectors** et les **confédérations**. Chaque préfixe porte des **attributs** (WM, WD, OT, ON) qui servent à appliquer une **politique de routage**. BGP ne gère ni l'**équilibrage de charge** ni la **congestion** et laisse peu de contrôle sur le **trafic entrant**.


