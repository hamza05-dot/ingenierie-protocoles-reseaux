# Routage : généralités

**Matière** : Ingénierie des Protocoles Réseaux (Tek-Up, ING-4)
**Source** : cours de Hanen Bouhadda (fichier `Ingenierie_des_protocoles_reseaux-OSPF-BGP.md`)
**Périmètre** : première partie du cours (généralités du routage). Les parties **OSPF** et **BGP** auront leur propre section, ajoutée quand nous les aurons étudiées.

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
- classer les protocoles : **IGP / EGP**, **vecteur de distance / états de liens**.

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

*Prochaines sections à ajouter : OSPF (coût, Hello, états d'adjacence, Router ID, aires, DR/BDR) et BGP (eBGP/iBGP, messages, automate).*
