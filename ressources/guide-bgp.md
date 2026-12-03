# Guide BGP : comment configurer, par tâche

Guide de révision **général** (pas lié à un TP). Chaque titre est une **tâche** : *comment la faire*, *s'il y a plusieurs façons*, et les **remarques** à connaître pour ne pas se tromper.

Légende : **[Cours]** = vient des slides ou du TP de la professeure ; **[Ajout]** = explication ou commande complémentaire, **non vue en TP** (standard Cisco IOS, à vérifier si le sujet l'exige).
Théorie : voir la partie BGP du [README du cours](../cours/ospf-bgp/README.md). Notions générales IOS : [`commandes-reseau.md`](commandes-reseau.md).

## Sommaire

1. [Les règles d'or](#0-les-règles-dor)
2. [Démarrer BGP](#1-démarrer-bgp)
3. [Déclarer un voisin eBGP](#2-déclarer-un-voisin-ebgp)
4. [Annoncer des réseaux](#3-annoncer-des-réseaux)
5. [Router ID](#4-router-id)
6. [Donner une route par défaut (côté FAI)](#5-donner-une-route-par-défaut)
7. [Déclarer un voisin iBGP](#6-déclarer-un-voisin-ibgp)
8. [Route reflector et confédération](#7-route-reflector-et-confédération)
9. [Influencer le choix de la route](#8-influencer-le-choix-de-la-route-attributs)
10. [Appliquer un changement de politique](#9-appliquer-un-changement-de-politique)
11. [Timers et sécurité](#10-timers-et-sécurité)
12. [Vérifier](#11-vérifier)
13. [Dépannage](#12-dépannage)

---

## 0. Les règles d'or

1. **BGP ne découvre pas ses voisins.** Chaque voisin est déclaré **à la main, sur les DEUX routeurs**, chacun pointant vers l'autre. [Cours]
2. Le numéro après `router bgp` est le **vrai numéro d'AS** du routeur (pas un numéro local comme en OSPF). Un routeur ne fait tourner **qu'un seul** processus BGP. [Ajout pour le « un seul »]
3. **eBGP** ou **iBGP** se décide par comparaison : `remote-as` **différent** de notre AS = eBGP ; **identique** = iBGP.
4. La commande `network` annonce un préfixe **seulement s'il existe déjà dans la table de routage, avec le même masque**.
5. BGP utilise **TCP port 179** : les deux adresses de voisins doivent pouvoir se **joindre** (ping).
6. Avec **un seul FAI**, **pas de BGP** : une route par défaut suffit. BGP sert au **multi-homing** et entre opérateurs. [Cours]
7. iBGP **ne retransmet pas** à d'autres voisins iBGP : il faut un **full mesh**, un **route reflector** ou une **confédération**. [Cours]
8. Après un changement de **politique** (filtre, attribut), appliquez-le avec `clear ip bgp ...` (section 9).

---

## 1. Démarrer BGP

```text
R2(config)# router bgp 65000
R2(config-router)#
```

**Remarques**

- Le nombre est **l'AS de ce routeur**. Dans un AS, **tous** les routeurs BGP utilisent le **même** numéro.
- Les AS **64512 à 65534** sont des numéros **privés** (utilisés dans les TP : 65000, 65001). [Ajout]
- Les routeurs qui **ne font pas** BGP (par exemple R1 du TP eBGP) n'ont aucune commande `router bgp` : ils utilisent une route par défaut.
- Si vous tapez un **autre** numéro alors que BGP tourne déjà, IOS refuse (un seul processus). Il faut `no router bgp <AS>` d'abord. [Ajout]

---

## 2. Déclarer un voisin eBGP

**But** : ouvrir une session BGP avec un routeur d'un **autre AS**.

```text
R2(config-router)# neighbor 209.165.200.1 remote-as 65001
```

- `209.165.200.1` = **l'adresse IP du voisin sur le lien commun**.
- `65001` = **l'AS du voisin**.

**Plusieurs façons ?** Pour eBGP, **une seule** façon normale : l'adresse du **lien direct**. (Variantes avancées : loopbacks avec `ebgp-multihop`, voir ci-dessous.)

**Règle des deux côtés** : l'autre routeur doit avoir la commande symétrique.

```text
ISP-1(config-router)# neighbor 209.165.200.2 remote-as 65000
```

**Remarques**

- **Attention** à l'IP : elle doit être celle du **voisin** (pas la vôtre), sur le **lien direct**.
- **Attention** au `remote-as` : il doit être l'AS **réel** du voisin. Un mauvais numéro fait échouer la session (le voisin répond par une NOTIFICATION).
- Par défaut, un voisin eBGP doit être **directement connecté** (même sous-réseau). Pour joindre un voisin plus loin (par exemple via loopbacks) : `neighbor <ip> ebgp-multihop 2`. [Ajout]
- Si un seul des deux côtés est configuré, la session ne monte pas (état **Active**).
- Ajouter une description : `neighbor 209.165.200.1 description LIEN-FAI`. [Ajout]

**Vérifier** : `show ip bgp summary` : l'état doit finir en **nombre** (voir section 12).

---

## 3. Annoncer des réseaux

**But** : dire à BGP **quels préfixes** votre AS annonce.

**Plusieurs façons**

| Façon | Commande | Quand |
|---|---|---|
| **1. `network`** [Cours] | `network 198.133.219.0 mask 255.255.255.248` | **Méthode des TP.** Réseaux connus du routeur |
| 2. `redistribute` [Ajout] | `redistribute connected` ou `redistribute static` | Déconseillé : on risque d'annoncer **trop** de choses |
| 3. `aggregate-address` [Ajout] | `aggregate-address 10.0.0.0 255.255.0.0` | Annoncer **un résumé** de plusieurs réseaux |

**La règle de la façon 1 (très importante)**

> `network` n'annonce le préfixe **que si ce même préfixe, avec le même masque, est déjà dans la table de routage** (route connectée, statique ou apprise par un IGP).

**Remarques**

- **`network` en BGP ≠ `network` en OSPF.** OSPF : « sur quelles interfaces j'active OSPF ». BGP : « j'annonce ce préfixe ».
- **Le masque doit correspondre exactement** : annoncer `198.133.219.0 mask 255.255.255.0` alors que le réseau réel est un `/29` **n'annonce rien**.
- Pour annoncer une **loopback**, utiliser le masque `255.255.255.255` (un /32).
- Sans la mention `mask`, IOS annonce le réseau **classful** (A, B ou C). Pour un sous-réseau, mettez **toujours** `mask`.
- Les réseaux annoncés doivent être **les vôtres** : LAN, loopbacks, liens que vous voulez rendre joignables.
- Un routeur **de transit** (AS 200 au milieu de trois AS) **retransmet** aux autres voisins eBGP les routes apprises : l'AS Path s'allonge.

**Vérifier** : `show ip bgp` (le préfixe apparaît), puis `show ip bgp summary` chez le voisin (`PfxRcd`).

---

## 4. Router ID

```text
R1(config-router)# bgp router-id 1.1.1.1
```

**Comment il est choisi (comme OSPF)** [Ajout] : manuel, sinon la plus grande IP de **loopback**, sinon la plus grande IP d'une interface active.

**Remarques**

- Il doit être **unique** parmi les routeurs BGP.
- Il est **échangé dans le message OPEN**.
- Après changement, il faut **réinitialiser** les sessions : `clear ip bgp *`. [Ajout]

---

## 5. Donner une route par défaut

**But** (côté FAI) : donner à un client une route par défaut **par BGP**.

**Plusieurs façons**

| Façon | Commandes (sur le FAI) | Remarque |
|---|---|---|
| **1. Méthode du TP** [Cours] | `ip route 0.0.0.0 0.0.0.0 Null0` puis, dans `router bgp`, `network 0.0.0.0` | La route `Null0` **crée** `0.0.0.0/0` dans la table, ce qui permet au `network` de l'annoncer |
| 2. `default-originate` [Ajout] | `neighbor 209.165.200.2 default-originate` | Envoie la route par défaut **à ce voisin seulement**, sans `network` |

**Remarques**

- **`Null0`** est une interface virtuelle « poubelle » : les paquets y sont **jetés**. Ici elle ne sert pas à transmettre, seulement à faire **exister** la route.
- Chez le client, la route apprise est notée **`B*`** (BGP, route par défaut) avec une distance de **20**.
- Si le client reçoit **déjà** une route par défaut par BGP, il n'a plus besoin de route statique sur ce lien.

---

## 6. Déclarer un voisin iBGP

**But** : relier deux routeurs BGP du **même AS**. [Ajout : non vu en TP]

```text
R2(config-router)# neighbor 3.3.3.3 remote-as 200                 ! même AS : iBGP
R2(config-router)# neighbor 3.3.3.3 update-source Loopback0
R2(config-router)# neighbor 3.3.3.3 next-hop-self
```

**Plusieurs façons**

| Façon | Principe | Remarque |
|---|---|---|
| **Adresse du lien direct** | `neighbor <ip du lien> remote-as <notre AS>` | Simple, mais la session tombe si ce lien tombe |
| **Loopbacks** (recommandé) | `neighbor <loopback> remote-as <notre AS>` **+ `update-source Loopback0`** | La session **survit** si un chemin de secours existe (grâce à l'IGP) |

**Remarques**

- Avec les **loopbacks**, l'**IGP (OSPF) doit annoncer les loopbacks**, sinon les voisins ne se joignent pas.
- **`update-source Loopback0` doit être mis des deux côtés** : chaque routeur doit utiliser sa loopback comme adresse source de TCP.
- **Problème du Next Hop** : iBGP **ne change pas** le Next Hop. Une route apprise d'un voisin eBGP garde comme Next Hop l'adresse de ce voisin externe, que les autres routeurs de l'AS **ne connaissent peut-être pas**. Solution : `neighbor <ip iBGP> next-hop-self` sur le routeur de bordure (ou annoncer le lien externe dans l'IGP).
- **Rappel de la règle** : une route reçue par iBGP n'est **pas** retransmise à d'autres voisins iBGP, d'où le full mesh : **n(n − 1)/2** sessions.

**Le rôle de l'IGP** : l'IGP (OSPF) transporte les routes **internes** et permet aux voisins iBGP de se joindre. iBGP transporte les routes **externes**.

---

## 7. Route reflector et confédération

**But** : réduire le nombre de sessions iBGP. [Ajout : non vu en TP, théorie dans le cours]

**Route reflector (RR)**

```text
RR(config-router)# neighbor 10.0.0.1 remote-as 100
RR(config-router)# neighbor 10.0.0.1 route-reflector-client
```

- La commande `route-reflector-client` se met **sur le RR uniquement**, une fois par client.
- Les **clients** sont configurés comme des voisins iBGP normaux, **seulement vers le RR** (une session chacun).
- 8 routeurs : **28** sessions en full mesh, **7** avec un RR.

**Confédération**

```text
R1(config)# router bgp 65050
R1(config-router)# bgp confederation identifier 100
R1(config-router)# bgp confederation peers 65100
```

- `65050` = numéro du **sous-AS** ; `identifier 100` = l'AS **vu de l'extérieur** ; `peers` = les **autres sous-AS** de la confédération (liens entre eux de type eBGP).

| | Route reflector | Confédération |
|---|---|---|
| Principe | Un routeur central + des clients | L'AS est **découpé en sous-AS** |
| Config | `route-reflector-client` | `bgp confederation identifier / peers` |

---

## 8. Influencer le choix de la route (attributs)

**But** : choisir **par où sort** le trafic, ou suggérer par où il **entre**.

**Quel attribut pour quel but** [Cours + Ajout]

| Je veux... | Attribut | Sens | Portée |
|---|---|---|---|
| **Choisir ma sortie** (trafic sortant) | **Local Preference** | La valeur **la plus haute** gagne (défaut 100) | Dans **mon AS** |
| **Suggérer l'entrée** (trafic entrant) à un voisin | **MED** | La valeur **la plus basse** gagne | Vers l'AS voisin |
| Rendre un chemin **moins attractif** pour les autres | **AS Path prepend** | Plus de numéros = chemin plus long = moins préféré | Vers l'extérieur |
| Marquer des routes | **Community** | — | Selon la politique |

**Comment : avec une `route-map`** [Ajout]

```text
R1(config)# route-map PREFERE-FAI-A permit 10
R1(config-route-map)# set local-preference 200
R1(config)# router bgp 100
R1(config-router)# neighbor 1.1.1.1 route-map PREFERE-FAI-A in
```

- `in` = appliquée aux routes **reçues** ; `out` = aux routes **envoyées**.
- Pour le **MED** : `set metric 50` et `out`. Pour le **prepend** : `set as-path prepend 100 100` et `out`.

**Ordre simplifié du choix de la meilleure route** [Ajout] : Weight (Cisco, local) → **Local Preference** (plus haut) → route locale → **AS Path** le plus court → Origin → **MED** le plus bas → eBGP avant iBGP → plus petit IGP metric vers le Next Hop → plus petit router ID.

**Remarques**

- **Attention** : Local Preference **ne sort pas de l'AS**. Pour agir sur le trafic **entrant**, on ne peut que **suggérer** (MED, prepend, communities) : BGP donne **peu de contrôle** sur le trafic entrant. [Cours : limitation]
- BGP ne fait **pas d'équilibrage de charge** ni de gestion de **congestion** : il choisit **une** meilleure route. [Cours]
- **Attributs obligatoires** : Next Hop, AS Path, Origin. [Cours]
- **AS Path** sert aussi à éviter les boucles : un routeur qui voit son **propre AS** dans le chemin **rejette** la route. [Ajout]

---

## 9. Appliquer un changement de politique

Quand vous changez un filtre ou un attribut, les routes déjà reçues **ne sont pas recalculées toutes seules**.

| Commande | Effet |
|---|---|
| `clear ip bgp * soft in` | Redemande les routes au voisin **sans couper** la session |
| `clear ip bgp * soft out` | Renvoie ses annonces au voisin **sans couper** la session |
| `clear ip bgp *` | **Coupe et relance** toutes les sessions (reset « dur ») |
| `clear ip bgp 209.165.200.1` | Idem, pour **un seul** voisin |

**Lien avec le cours** : `soft in` utilise le message **ROUTE-REFRESH**, dont la capacité est **négociée dans l'OPEN**. [Cours]

**Remarque** : le reset dur **interrompt le trafic** le temps de remonter la session. Préférez `soft`.

---

## 10. Timers et sécurité

| Tâche | Commande | Remarque |
|---|---|---|
| Changer Keepalive / Hold | `neighbor <ip> timers 30 90` (ou `timers bgp 30 90` pour tous) | Par défaut **30 s / 90 s** [Cours]. Le Hold = 3 × Keepalive. Les deux voisins **négocient** la valeur [Ajout] |
| Mot de passe de session | `neighbor <ip> password MonSecret` | Même mot de passe **des deux côtés**, sinon la session ne monte pas [Ajout] |
| Couper un voisin | `neighbor <ip> shutdown` | Le voisin passe en `Idle (Admin)`. Retour : `no neighbor <ip> shutdown` [Ajout] |

---

## 11. Vérifier

| Commande | Ce qu'elle montre | À regarder |
|---|---|---|
| `show ip bgp summary` | **Une ligne par voisin** | Colonne **State/PfxRcd** : un **nombre** = session **Established** avec N préfixes reçus. `Idle` ou `Active` = session non établie |
| `show ip bgp` | La **table BGP** (tous les préfixes et leurs attributs) | `>` = meilleure route, `*` = valide, **Next Hop**, **AS Path** |
| `show ip bgp neighbors` | Détails d'un voisin | La ligne *BGP state = Established* [Ajout] |
| `show ip route` / `show ip route bgp` | La table de routage | Code **`B`** = apprise par BGP, **`B*`** = route par défaut BGP. Distance **20** pour eBGP, **200** pour iBGP [Ajout] |
| `show ip interface brief` | Interfaces | `up/up` partout sur les liens utilisés |
| `ping` | Connectivité | Test final, **depuis un PC ou un routeur** |
| `copy running-config startup-config` | Sauvegarde | À la fin |

**Lire `State/PfxRcd`**

| Valeur | Signification |
|---|---|
| Un **nombre** (0, 1, 5...) | Session **Established**. Le nombre = préfixes reçus du voisin |
| **0** | Session OK mais **aucun préfixe reçu** : le voisin n'annonce rien (voir dépannage) |
| **Idle** | Le routeur **n'essaie pas** de se connecter (pas de route vers le voisin, voisin coupé...) |
| **Active** | Le routeur **essaie**, mais la connexion TCP échoue |
| **Idle (Admin)** | Voisin coupé par `neighbor ... shutdown` |

---

## 12. Dépannage

| Symptôme | Cause probable | Que faire |
|---|---|---|
| **Idle** | Pas de route vers l'adresse du voisin, ou l'interface est éteinte | `ping` du voisin, `show ip interface brief` |
| **Active** | Le voisin n'est pas configuré **de l'autre côté**, **mauvaise IP**, pas de connectivité, ou un filtre bloque le **port TCP 179** | Vérifier `neighbor` **des deux côtés**, `ping`, adresses |
| La session monte puis retombe | **`remote-as` faux** (NOTIFICATION), ou **router ID** identique, ou mot de passe différent | Comparer le `remote-as` avec le **vrai** AS du voisin ; `show ip bgp neighbors` |
| **Established**, mais **0 préfixe reçu** | Le voisin n'annonce rien : `network` absent, ou préfixe **absent de sa table de routage**, ou **masque différent** | Sur le voisin : `show ip route` (le préfixe existe-t-il **exactement** ?) et `show ip bgp` |
| Préfixe dans `show ip bgp` mais **absent de `show ip route`** | **Next Hop inaccessible** (typique en iBGP) | `next-hop-self` ou annoncer le lien externe dans l'IGP |
| Route en `show ip bgp`, **ping échoue** | Pas de route **retour** : l'autre AS n'a pas appris votre réseau | Vérifier que vous **annoncez** bien le réseau source du ping |
| Les routeurs internes n'apprennent pas les routes externes | iBGP **non transitif** : manque le **full mesh** (ou RR) | Vérifier les sessions iBGP entre **tous** les routeurs BGP |
| Changement de politique sans effet | Les routes ne sont pas recalculées | `clear ip bgp * soft in` |
| Lien série `down/down` | L'autre extrémité éteinte, câble sur le mauvais port, ou DCE/DTE inversés | `show ip interface brief`, `show controllers Serial0/0/1` |
| `This command applies only to DCE interfaces` | Normal sur le côté **DTE** | Ne mettre `clock rate` que côté **DCE** |
| Commande refusée avec `^` | Faute de frappe ou mauvais mode | Lire le mot sous `^`, vérifier le prompt |

---

## Check-list avant de dire « ça marche »

1. Les liens sont `up/up` et les voisins se **pinguent**.
2. Les `neighbor` sont **sur les deux routeurs**, avec la **bonne IP** et le **bon `remote-as`**.
3. `show ip bgp summary` : **nombre** dans `State/PfxRcd` pour chaque voisin.
4. Chaque `network` a le **même préfixe et masque** que la table de routage.
5. `show ip route` contient les routes **`B`** attendues.
6. `ping` de bout en bout (et le **retour** existe aussi).
7. `copy running-config startup-config`.
