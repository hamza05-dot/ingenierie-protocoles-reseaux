# Commandes réseau

Fiche de référence des commandes rencontrées dans le cours **Ingénierie des Protocoles Réseaux**.
Seules les commandes étudiées ensemble sont ajoutées.

Légende : **[Cours]** = vient des slides de la professeure ; **[Ajout]** = explication complémentaire, absente des slides.

## Sommaire

- [Routage (IOS Cisco)](#routage-ios-cisco)
  - [show ip route](#show-ip-route)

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
