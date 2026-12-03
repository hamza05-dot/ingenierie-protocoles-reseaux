# Guide OSPF : comment configurer, par tâche

Guide de révision **général** (pas lié à un TP). Chaque titre est une **tâche** : *comment la faire*, *s'il y a plusieurs façons*, et les **remarques** à connaître pour ne pas se tromper.

Légende : **[Cours]** = vient des slides ; **[Ajout]** = explication complémentaire. Les commandes viennent des TP et de la fiche `tps/tp-ospf/README.md`.
Les notions générales (modes, interfaces, routes statiques) sont dans [`commandes-reseau.md`](commandes-reseau.md).

## Sommaire

1. [Les règles d'or](#0-les-règles-dor)
2. [Créer / activer OSPF](#1-créer--activer-ospf)
3. [Router ID](#2-router-id)
4. [Interface passive](#3-interface-passive)
5. [DR / BDR et priorité](#4-dr--bdr-et-priorité)
6. [Changer le coût](#5-changer-le-coût-metric)
7. [Propager une route par défaut](#6-propager-une-route-par-défaut)
8. [Redistribuer des routes statiques](#7-redistribuer-des-routes-statiques)
9. [Timers Hello / Dead](#8-timers-hello--dead)
10. [Type de réseau point-à-point](#9-type-de-réseau-point-à-point)
11. [Authentification MD5](#10-authentification-md5)
12. [Multi-area, stub, NSSA](#11-multi-area-stub-nssa)
13. [OSPFv3 (IPv6)](#12-ospfv3-ipv6)
14. [Vérifier](#13-vérifier)
15. [Dépannage](#14-dépannage)

---

## 0. Les règles d'or

1. Deux routeurs deviennent **voisins** seulement si ces points sont **identiques** : **area**, **sous-réseau et masque**, **timers Hello/Dead**, **authentification**, **type de réseau**. Et chaque routeur a un **router ID unique**.
2. Le **numéro de processus** (`router ospf 10`) est **local** : il n'a pas besoin d'être le même sur les autres routeurs. L'**area**, elle, doit correspondre.
3. L'**area 0** est le **backbone**. Toutes les autres areas doivent être reliées à l'area 0.
4. `passive-interface` va **uniquement** sur les interfaces qui ne sont **pas reliées à un autre routeur OSPF** (voir section 3).
5. **Après un changement** de router ID ou de priorité DR, il faut **redémarrer** le processus : `clear ip ospf process`.
6. Toujours **sauvegarder** : `copy running-config startup-config`.

---

## 1. Créer / activer OSPF

**But** : démarrer le processus OSPF, puis dire **quelles interfaces** participent.

**Étape 1 : créer le processus**

```text
R1(config)# router ospf 10
R1(config-router)#
```

- `10` est le **numéro de processus** : local, entre 1 et 65535.
- Le prompt devient `R1(config-router)#`.

**Étape 2 : activer OSPF sur les interfaces** : il y a **2 façons** (équivalentes).

| | Façon 1 : `network` | Façon 2 : sur l'interface |
|---|---|---|
| Mode | `R(config-router)#` | `R(config-if)#` |
| Commande | `network 10.0.0.0 0.0.0.3 area 0` | `ip ospf 10 area 0` |
| Principe | Active OSPF sur **toutes les interfaces dont l'IP est dans** ce réseau (adresse + **wildcard**) | Active OSPF sur **cette interface** |
| À utiliser quand | Le TP dit « utilisez les commandes network et les wildcards » | Le TP dit « configurez OSPF sur l'interface » |

**Raccourci** : `network 0.0.0.0 255.255.255.255 area 0` active OSPF sur **toutes** les interfaces du routeur.

**Wildcard = 255.255.255.255 moins le masque**

| Préfixe | /30 | /29 | /28 | /27 | /26 | /25 | /24 |
|---|---|---|---|---|---|---|---|
| Masque | 255.255.255.252 | .248 | .240 | .224 | .192 | .128 | .0 |
| Wildcard | 0.0.0.3 | 0.0.0.7 | 0.0.0.15 | 0.0.0.31 | 0.0.0.63 | 0.0.0.127 | 0.0.0.255 |

**Remarques**

- **Attention** : le `network` ne dit pas « annonce ce réseau tel quel ». Il dit « active OSPF sur les interfaces **dont l'IP tombe dans cette plage** ». OSPF annonce ensuite le **vrai sous-réseau de l'interface**. [Ajout]
- Si l'IP de l'interface n'est pas dans la plage du `network`, **OSPF n'est pas activé** sur cette interface, donc pas de voisin et pas de route.
- Le numéro d'**area doit être le même** des deux côtés d'un lien.
- Choisissez **une** façon et gardez-la sur le routeur : mélanger les deux rend la lecture difficile. [Ajout]
- Les **interfaces LAN** (vers PC) doivent aussi être couvertes par un `network` pour que leur réseau soit annoncé. On les met ensuite en **passive** (section 3).

**Vérifier** : `show ip ospf neighbor`, `show ip protocols`, `show ip route ospf`.

---

## 2. Router ID

**But** : donner une **identité unique** à chaque routeur dans OSPF.

**Comment choisir (3 façons, dans cet ordre de priorité)**

| Ordre | Source | Commande |
|---|---|---|
| 1 | **Manuel** (le plus sûr) | `router-id 1.1.1.1` en mode `R(config-router)#` |
| 2 | **Plus grande IP de loopback** active | `interface loopback 0` puis `ip address 1.1.1.1 255.255.255.255` |
| 3 | **Plus grande IP** d'une interface active | rien à faire (par défaut) |

**Remarques**

- Le router ID a **la forme d'une adresse IP** mais ce n'est **pas** une adresse joignable.
- Il doit être **unique** dans le réseau. Deux routeurs avec le même ID ne forment pas de voisinage correct.
- **Attention** : si vous changez le router ID **après** que les voisins sont formés, il n'est pas pris en compte tout de suite. Il faut `clear ip ospf process` (répondre `yes`).
- La **loopback** est pratique car elle ne tombe **jamais** : l'ID reste stable. [Ajout]
- Utilisé aussi pour **départager** l'élection du DR quand les priorités sont égales (section 4).

**Vérifier** : `show ip protocols` ou `show ip ospf` (ligne *Router ID*).

---

## 3. Interface passive

**But** : empêcher OSPF d'**envoyer et recevoir des Hello** sur une interface, mais **continuer d'annoncer son réseau**.

**Comment (2 façons)**

```text
! Façon 1 : interface par interface
R1(config-router)# passive-interface g0/0/0

! Façon 2 : tout passif, puis on réactive les liens vers d'autres routeurs
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface s0/1/0
```

| Façon | Quand la choisir |
|---|---|
| 1 | Peu d'interfaces LAN |
| 2 | **Beaucoup** d'interfaces LAN, peu de liens vers des routeurs |

**La règle la plus importante**

> Une interface **passive** doit être une interface **qui n'est PAS reliée à un autre routeur OSPF** : un LAN avec des PC/switch, ou le lien vers le FAI.

Si vous mettez `passive-interface` sur un **lien entre deux routeurs OSPF**, **le voisinage ne se forme plus** : plus de Hello, donc plus de routes apprises par ce lien.

**Remarques**

- Le réseau de l'interface passive reste **annoncé** (il faut quand même un `network` qui le couvre).
- Avec `passive-interface default`, **n'oubliez pas** les `no passive-interface` sur les liens routeur-routeur. Sinon **aucun** voisin ne se forme.
- Intérêt : moins de trafic inutile et **plus de sécurité** (personne ne peut former un voisinage depuis le LAN). [Ajout]
- Le lien vers le FAI est aussi passif (le FAI ne fait pas partie de notre OSPF).

**Vérifier** : `show ip protocols` (section *Passive Interface(s)*).

---

## 4. DR / BDR et priorité

**But** : choisir quel routeur est le **DR** (*Designated Router*) sur un réseau **multi-accès** (Ethernet).

**Comment influencer l'élection**

```text
R1(config)# interface g0/0/0
R1(config-if)# ip ospf priority 255
```

| Valeur | Effet |
|---|---|
| **255** | Maximum : gagne l'élection |
| **1** | Valeur par défaut |
| **0** | **Ne sera jamais DR ni BDR** |

**Règle d'élection** [Cours] : le DR est le routeur avec la **plus haute priorité** ; en cas d'égalité, le **plus grand router ID**. Le deuxième devient **BDR**.

**Remarques**

- L'élection n'existe **que sur les réseaux multi-accès** (Ethernet). **Pas sur un lien série point-à-point** : le voisin y apparaît `FULL/ -`.
- L'élection **n'est pas préemptive** : un DR déjà élu **reste** DR même si vous mettez une priorité plus haute sur un autre routeur. Il faut **redémarrer** OSPF : `clear ip ospf process` (sur les routeurs concernés), ou allumer le futur DR en premier.
- La priorité se met **sur l'interface** reliée au réseau multi-accès, pas dans `router ospf`.
- Les routeurs qui ne sont ni DR ni BDR sont des **DROTHER**. **Deux DROTHER restent en `2-WAY`** entre eux : c'est **normal**. Ils sont en `FULL` seulement avec le DR et le BDR.
- Adresses multicast : **224.0.0.5** = tous les routeurs OSPF ; **224.0.0.6** = DR et BDR.
- Alternative : `ip ospf network point-to-point` supprime l'élection (section 9).

**Vérifier** : `show ip ospf neighbor` (colonne *State* : FULL/DR, FULL/BDR, 2WAY/DROTHER) et `show ip ospf interface g0/0/0`.

---

## 5. Changer le coût (metric)

**But** : influencer **quel chemin** OSPF choisit. **Coût = bande passante de référence / bande passante de l'interface.** Le coût d'une route = la **somme** des coûts des interfaces de **sortie** le long du chemin.

**Comment (3 façons)**

| Façon | Commande | Mode | Effet |
|---|---|---|---|
| **1. Fixer le coût** | `ip ospf cost 50` | interface | Valeur imposée sur **cette interface** |
| **2. Changer la bande passante** | `bandwidth 1000` | interface | En **Kbps**. Change le coût **calculé**, pas la vraie vitesse |
| **3. Changer la référence** | `auto-cost reference-bandwidth 10000` | router | En **Mbps**. Affecte **toutes** les interfaces |

**Coûts selon la référence**

| Lien | Réf. 100 (défaut) | Réf. 1000 | Réf. 10000 |
|---|---|---|---|
| Série T1 (1,544 Mbps) | 64 | 647 | 6476 |
| Ethernet 10 Mbps | 10 | 100 | 1000 |
| FastEthernet 100 Mbps | 1 | 10 | 100 |
| Gigabit 1000 Mbps | 1 | 1 | 10 |

**Remarques**

- **Attention** : avec la référence par défaut (100), **FastEthernet et Gigabit ont le même coût 1**. OSPF ne les distingue pas. Pour les différencier, changez la référence (façon 3).
- `auto-cost reference-bandwidth` doit avoir **la même valeur sur tous les routeurs**, sinon les coûts ne sont pas comparables.
- `ip ospf cost` **l'emporte** sur le calcul automatique. [Ajout]
- `bandwidth` n'accélère rien : il ne change que **l'information** donnée à OSPF.
- Pour **favoriser** un chemin, **baissez** son coût.

**Vérifier** : `show ip ospf interface brief` (colonne *Cost*), `show interfaces` (ligne *BW*).

---

## 6. Propager une route par défaut

**But** : le routeur de bordure (relié au FAI) dit aux autres routeurs « envoyez-moi tout ce que vous ne connaissez pas ».

**Comment**

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 s0/1/1      ! 1. route par défaut statique
R1(config)# router ospf 10
R1(config-router)# default-information originate  ! 2. l'annoncer dans OSPF
```

| Variante | Effet |
|---|---|
| `default-information originate` | Annonce la route par défaut **seulement si le routeur en possède une** |
| `default-information originate always` | L'annonce **même sans** route par défaut réelle |

**Remarques**

- Sans la route statique, `default-information originate` **n'annonce rien**.
- Cette commande se met **uniquement sur le routeur de bordure**.
- Sur les autres routeurs, la route apparaît avec le code **`O*E2`** dans `show ip route`.

---

## 7. Redistribuer des routes statiques

**But** : faire apprendre aux autres routeurs des routes statiques que vous avez configurées.

```text
R1(config-router)# redistribute static subnets
```

**Remarques**

- Sans le mot **`subnets`**, les sous-réseaux ne sont pas redistribués (seuls les réseaux « classful » le sont). [Ajout]
- Ces routes sont de type **E2** (externes). Le routeur qui les injecte devient un **ASBR**.

---

## 8. Timers Hello / Dead

**But** : changer la fréquence des Hello et le délai avant de déclarer un voisin mort.

```text
R1(config-if)# ip ospf hello-interval 20
R1(config-if)# ip ospf dead-interval 80
```

**Valeurs par défaut** : Hello **10 s**, Dead **40 s** (diffusion et point-à-point) ; Hello 30 / Dead 120 sur réseaux non-diffusion.

**Remarques**

- **Les timers doivent être identiques des deux côtés**, sinon **aucun voisinage**.
- Règle : **Dead = 4 × Hello**. [Ajout] Sur IOS, si vous changez seulement le Hello, le Dead se recalcule automatiquement à 4 × Hello.
- La commande se met **sur l'interface**, pas dans `router ospf`.

**Vérifier** : `show ip ospf interface g0/0/0` (lignes *Hello* et *Dead*).

---

## 9. Type de réseau point-à-point

```text
R1(config-if)# ip ospf network point-to-point
```

**Quand** : un lien Ethernet entre **exactement deux routeurs**. Il n'y a alors **pas d'élection DR/BDR** et la convergence est plus rapide.

**Remarque** : à mettre **des deux côtés**, sinon les types de réseau ne correspondent pas (cause de non-voisinage).

---

## 10. Authentification MD5

```text
R1(config-if)# ip ospf authentication message-digest
R1(config-if)# ip ospf message-digest-key 1 md5 MaCle
```

**Remarques**

- **Même numéro de clé et même mot de passe des deux côtés**, sinon le voisin est rejeté.
- L'authentification est un des éléments qui doivent **correspondre** pour former un voisinage (règle d'or n°1).

---

## 11. Multi-area, stub, NSSA

**Rôles** [Cours]

- **ABR** : routeur qui a des interfaces dans **plusieurs areas**.
- **ASBR** : routeur qui **injecte des routes externes** dans OSPF.
- **Pourquoi des areas** : bases de données plus petites, moins de CPU, moins de mises à jour, **résumé** de routes.

**Types de LSA**

| Type | Nom | Créé par |
|---|---|---|
| 1 | Router | chaque routeur |
| 2 | Network | le **DR** |
| 3 | Summary | un **ABR** (entre areas) |
| 5 | External | un **ASBR** |

**Configurer plusieurs areas** : on met simplement des numéros d'area différents dans les `network` (ou `ip ospf 10 area 1`).

```text
R2(config-router)# network 10.0.0.0 0.0.0.3 area 0
R2(config-router)# network 20.0.0.0 0.0.0.3 area 1
```

Ici R2 est un **ABR** (area 0 et area 1).

**Zones spéciales**

| Commande | Effet | Où la mettre |
|---|---|---|
| `area 1 stub` | L'area ne reçoit **pas** les routes externes ; une route par défaut les remplace | **Tous** les routeurs de l'area 1 |
| `area 1 stub no-summary` | *Totally stubby* : bloque aussi les routes **inter-area** | `no-summary` sur l'**ABR seulement** ; `stub` sur les autres |
| `area 1 nssa` | *Not-so-stubby* : zone stub qui doit contenir un ASBR | Tous les routeurs de l'area |

**Remarques**

- Toutes les areas doivent se connecter à l'**area 0**.
- `area X stub` doit être configuré **sur tous les routeurs de l'area**, sinon le voisinage échoue (la case « stub » doit correspondre).

---

## 12. OSPFv3 (IPv6)

| Commande | Mode | Rôle |
|---|---|---|
| `ipv6 unicast-routing` | global | Active le routage IPv6 (**en premier**) |
| `ipv6 router ospf 10` | global | Démarre OSPFv3 |
| `router-id 1.1.1.1` | router | **Obligatoire** si le routeur n'a aucune adresse IPv4 |
| `ipv6 ospf 10 area 0` | interface | Active OSPFv3 sur l'interface (**il n'y a pas de `network`** en OSPFv3) |

---

## 13. Vérifier

| Commande | Ce qu'elle montre | Quand l'utiliser |
|---|---|---|
| `show ip ospf neighbor` | Voisins et états (FULL, 2WAY, DR/BDR/DROTHER) | **Premier test** si un voisin manque |
| `show ip ospf interface brief` | Une ligne par interface : coût, état, area | Contrôler tous les coûts d'un coup |
| `show ip ospf interface g0/0/0` | Area, coût, timers, priorité, DR/BDR, type de réseau | Chercher un problème de timers ou de priorité |
| `show ip protocols` | Router ID, réseaux annoncés, interfaces passives, distance | Vérifier router ID et passives |
| `show ip route` / `show ip route ospf` | Table de routage / routes OSPF seulement | Vérifier les routes apprises |
| `show ip ospf` | Détails du processus (router ID, areas, référence) | État général |
| `show ip ospf database` | La base de liens (LSA) | Multi-area, comprendre ce que le routeur sait |
| `show running-config \| section ospf` | Seulement les lignes OSPF de la config | Prouver ce qui est configuré |
| `ping` / `traceroute` | Connectivité / chemin | Test final |
| `debug ip ospf adj` | Messages d'adjacence en direct | Un voisin ne monte pas. Arrêter avec `undebug all` |

**Codes de la table de routage** : `O` OSPF, `O IA` inter-area, `O*E2` route par défaut apprise par OSPF, `S*` route par défaut statique, `C` connecté, `L` locale.

**États d'un voisin** : Down, Init, 2-Way, ExStart, Exchange, Loading, **Full**.
- Bloqué en **ExStart** = souvent un **MTU différent**.
- **2-Way** entre deux DROTHER = normal.

---

## 14. Dépannage

| Problème | Cause probable | Quoi regarder |
|---|---|---|
| **Aucun voisin** | Area, sous-réseau/masque, timers, authentification ou type de réseau différents | `show ip ospf interface` |
| **Aucun voisin, un lien précis** | **`passive-interface`** mis sur un lien routeur-routeur | `show ip protocols` |
| Aucun voisin | Interface éteinte (`shutdown`) ou pas d'IP | `show ip interface brief` |
| Aucun voisin | Router ID **identique** sur deux routeurs | `show ip protocols` |
| Voisin bloqué en **2-Way** | Normal entre deux DROTHER | — |
| Voisin bloqué en **ExStart** | MTU différent | `show interfaces` |
| **Route manquante** | `network` faux ou manquant, interface hors plage | `show ip protocols` |
| Route par défaut absente chez les voisins | Pas de `default-information originate`, ou pas de route statique d'abord | `show ip route` chez le voisin |
| **Coût incorrect** | Référence différente, `bandwidth` sur le port, ou lien négocié plus bas | `show ip ospf interface`, `show interfaces` (BW) |
| **Router ID inchangé** | Processus pas redémarré | `clear ip ospf process` |
| **DR non modifié** | L'élection n'est pas préemptive | `clear ip ospf process` |
| Commande refusée avec `^` | Faute de frappe ou mauvais mode | Lire le mot sous `^`, vérifier le prompt |

---

## Check-list avant de dire « ça marche »

1. Les interfaces sont `up/up` (`show ip interface brief`).
2. `show ip ospf neighbor` montre les voisins en **FULL** (ou 2-Way entre DROTHER).
3. `show ip route` contient les routes `O` attendues.
4. Les **passives** sont sur les ports LAN/FAI, **pas** sur les liens routeur-routeur.
5. `ping` de bout en bout.
6. `copy running-config startup-config`.
