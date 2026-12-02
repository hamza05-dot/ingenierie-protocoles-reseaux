# OSPF study sheet (commands + when to use them)

## 0. OSPF in 30 seconds

- OSPF is a **link-state** routing protocol. Every router learns the whole map of the network, then runs the **SPF (Dijkstra)** algorithm to pick the best path.
- The best path is the one with the **lowest total cost**.
- Routers must first become **neighbors**, then exchange routes.
- **Area 0** is the backbone. A small lab uses only area 0 (single-area).
- Administrative distance of OSPF is **110**.

---

## 1. The CLI modes (the prompt tells you where you are)

| Prompt | Mode | How to get there | What you do here |
|---|---|---|---|
| `R>` | User EXEC | login | almost nothing |
| `R#` | Privileged EXEC | `en` | `show`, `ping`, `copy`, `clear` |
| `R(config)#` | Global config | `conf t` | create the OSPF process, enter an interface, static routes |
| `R(config-router)#` | Router config | `router ospf 10` | settings for the whole OSPF process |
| `R(config-if)#` | Interface config | `interface g0/0/0` | settings for one interface |

**Moving around:** `exit` = back one level. `end` (or Ctrl+Z) = straight to `#`. `no <command>` = undo a command. `?` = help, Tab = auto-complete.

---

## 2. Commands in global config `R(config)#`

| Command | What it does | When to use it |
|---|---|---|
| `router ospf 10` | Starts the OSPF process 10 and enters router mode | First step on every router. The number is local, it does **not** have to match other routers (unless the lab says so) |
| `interface g0/0/0` | Enters an interface | Before any interface command (`ip ospf ...`) |
| `ip route 0.0.0.0 0.0.0.0 s0/1/1` | Static default route out of an interface (or `... <next-hop IP>`) | On the edge router that connects to the ISP/Internet |
| `interface loopback 0` | Creates a virtual interface that never goes down | To get a stable router ID, or to simulate a network |

---

## 3. Commands in router config `R(config-router)#`

| Command | What it does | When to use it |
|---|---|---|
| `network 10.0.0.0 0.0.0.3 area 0` | Turns OSPF on for every interface whose IP falls inside this network (address + **wildcard mask**) and advertises it | Method 1 to enable OSPF. Use it when the lab says "use network statements and wildcard masks". Area must match on both sides of a link |
| `network 0.0.0.0 255.255.255.255 area 0` | Matches all interfaces | Shortcut to enable OSPF everywhere on a router |
| `router-id 1.1.1.1` | Sets the router ID manually | When the lab gives router IDs, or you want predictable IDs. Do it **before** neighbors form, or run `clear ip ospf process` afterwards |
| `passive-interface g0/0/0` | The interface stops sending/receiving hellos. Its network is **still advertised** | On LAN ports that face PCs/switches only (no other router). Saves bandwidth, better security. Also on the link to the ISP |
| `passive-interface default` | Makes **all** interfaces passive | When most ports are LAN ports. Then undo the ones facing routers |
| `no passive-interface s0/1/0` | Makes one interface active again | Together with `passive-interface default`, on links to other routers |
| `default-information originate` | Advertises your default route to all OSPF routers | On the router that has the default route (the one connected to the ISP). So the other routers learn it automatically |
| `default-information originate always` | Advertises a default route even if you don't have one | Only if you want to advertise it without a real default route |
| `redistribute static subnets` | Injects static routes into OSPF | When you have static routes the other routers must learn |
| `auto-cost reference-bandwidth 10000` | Changes the number used to compute cost (in Mbps) | When links are faster than FastEthernet, or when the lab asks for specific costs (Gigabit 10, FastEthernet 100). **Same value on every router** |
| `maximum-paths 4` | How many equal-cost paths are used | Load balancing (default is already 4) |
| `area 1 stub` | Makes area 1 a stub area | Multi-area: area gets no external routes (a default route replaces them). Set on every router of that area |
| `area 1 stub no-summary` | Totally stubby area | On the ABR only, plus `stub` on the others. Blocks external **and** inter-area routes |
| `area 1 nssa` | Not-so-stubby area | Stub area that must contain an ASBR |

---

## 4. Commands in interface config `R(config-if)#`

| Command | What it does | When to use it |
|---|---|---|
| `ip ospf 10 area 0` | Enables OSPF directly on this interface | Method 2 to enable OSPF. Use it when the lab says "configure OSPF on the interface". It works the same as `network` |
| `ip ospf priority 255` | Sets the DR election priority (0-255, default 1) | When one router must be the **DR** (255 wins). `0` = never DR/BDR. Only matters on multi-access (Ethernet) links. Not pre-emptive: an existing DR stays until OSPF restarts (`clear ip ospf process`) |
| `ip ospf cost 50` | Sets this interface's cost by hand | When the lab says "set the cost of interface X to N". Use it to steer traffic to a path |
| `bandwidth 1000` | Sets the bandwidth OSPF uses for the cost (in **Kbps**) | When the real link speed is different from the default. It does **not** change the real speed |
| `ip ospf hello-interval 20` | How often hellos are sent (default 10) | When the lab asks for different timers. **Both sides must match** |
| `ip ospf dead-interval 80` | Time before a silent neighbor is declared dead (default 40) | Same as above. Rule: Dead = 4 x Hello |
| `ip ospf network point-to-point` | Treats an Ethernet link as point-to-point | Ethernet link between exactly **two** routers. No DR/BDR election, faster convergence |
| `ip ospf authentication message-digest` | Turns on MD5 authentication | When the lab asks for secure OSPF. Use it with the key command below |
| `ip ospf message-digest-key 1 md5 <key>` | Sets the MD5 key | Same key and ID on both sides, or the neighbor drops |

---

## 5. Commands in privileged EXEC `R#`

| Command | What it does | When to use it |
|---|---|---|
| `show ip ospf neighbor` | Lists neighbors and states (FULL, 2-WAY, DR/BDR/DROTHER) | First check when a neighbor is missing, and to prove adjacencies |
| `show ip ospf interface g0/0/0` | Shows area, cost, timers, priority, DR/BDR, network type | To verify cost, timers or priority, or to find a timer mismatch |
| `show ip ospf interface brief` | One line per interface: cost, state, area | Quick check of all costs at once |
| `show ip protocols` | Router ID, networks advertised, passive interfaces, distance | To check router ID and which networks OSPF is running on |
| `show ip route` | The full routing table | To check routes learned and the default route |
| `show ip route ospf` | Only the OSPF routes | When the table is long |
| `show ip ospf` | Process details (router ID, areas, SPF runs) | To check the reference bandwidth and general OSPF status |
| `show ip ospf database` | The link-state database (LSAs) | To understand what the router knows, or in multi-area labs |
| `show running-config \| section ospf` | Only the OSPF lines of the config | To prove what you configured |
| `show interfaces g0/0/0` | Interface status, bandwidth (BW), speed | When the cost looks wrong (check `BW`) |
| `ping <ip>` | Tests connectivity | Final test, from a PC to a remote host |
| `traceroute <ip>` | Shows each hop | To see the path packets take |
| `clear ip ospf process` | Restarts OSPF (asks "yes") | After changing `router-id`, or to force a new DR election |
| `debug ip ospf adj` | Live messages about adjacency | Neighbors won't come up and you need the reason. Stop with `undebug all` |
| `copy running-config startup-config` | Saves the config | At the end, otherwise it is lost on reload |

---

## 6. OSPFv3 (IPv6), the differences

| Command | Mode | When to use it |
|---|---|---|
| `ipv6 unicast-routing` | global | First, to enable IPv6 routing |
| `ipv6 router ospf 10` | global | Starts OSPFv3 |
| `router-id 1.1.1.1` | router | **Required** if the router has no IPv4 address |
| `ipv6 ospf 10 area 0` | interface | Enables OSPFv3 on an interface (there is no `network` command in OSPFv3) |
| `show ipv6 ospf neighbor` / `show ipv6 route ospf` | `#` | Verification |

---

## 7. Lab recipe: what to do, in order

1. **Interfaces** have IPs and are up (`no shutdown`).
2. **Start OSPF:** `router ospf 10`.
3. **Enable OSPF:** `network ... area 0` (router mode) **or** `ip ospf 10 area 0` (interface mode).
4. **Router ID** if requested: `router-id x.x.x.x`.
5. **Passive** on LAN ports (and the ISP link).
6. **DR control** if requested: `ip ospf priority`.
7. **Default route** on the edge router, then `default-information originate`.
8. **Costs and timers** if requested: `auto-cost`, `ip ospf cost`, `hello/dead`.
9. **Verify:** `show ip ospf neighbor`, `show ip route`, `ping`.
10. **Save:** `copy running-config startup-config`.

---

## 8. Formulas and rules to know by heart

**Wildcard mask** = 255.255.255.255 minus the subnet mask.

| Prefix | /30 | /29 | /28 | /27 | /26 | /25 | /24 |
|---|---|---|---|---|---|---|---|
| Wildcard | 0.0.0.3 | 0.0.0.7 | 0.0.0.15 | 0.0.0.31 | 0.0.0.63 | 0.0.0.127 | 0.0.0.255 |

**Cost** = reference bandwidth / interface bandwidth. A route's metric is the **sum** of the costs of the outgoing interfaces along the path.

| Link | Reference 100 (default) | Reference 1000 | Reference 10000 |
|---|---|---|---|
| Serial T1 (1.544 Mbps) | 64 | 647 | 6476 |
| Ethernet 10 Mbps | 10 | 100 | 1000 |
| FastEthernet 100 Mbps | 1 | 10 | 100 |
| Gigabit 1000 Mbps | 1 | 1 | 10 |

**Two routers become neighbors only if these match:** area, subnet, Hello/Dead timers, authentication, network type, and each has a unique router ID.

**Default timers:** Hello 10 / Dead 40 (broadcast and point-to-point). Hello 30 / Dead 120 on non-broadcast.

**Neighbor states:** Down, Init, 2-Way, ExStart, Exchange, Loading, **Full**.
- Two DROTHER routers stay at **2-Way** with each other, which is normal.
- Stuck in **ExStart** usually means an MTU mismatch.

**DR/BDR election**
- Only on multi-access broadcast networks (Ethernet), never on point-to-point serial links.
- Winner = highest priority, then highest router ID.
- Not pre-emptive.
- Multicast: 224.0.0.5 = all OSPF routers, 224.0.0.6 = DR and BDR.
- A point-to-point neighbor shows as `FULL/ -`.

**Router ID choice:** manual `router-id`, else the highest loopback IP, else the highest active interface IP.

**Routing table codes:** `O` OSPF, `O IA` inter-area, `O*E2` default route learned from OSPF (external type 2), `S*` static default, `C` connected, `L` local.

**Passive interface:** the network is still advertised, but no neighbor forms on that port.

---

## 9. Theory that often comes up

**Packet types:** Hello (find and keep neighbors), DBD (summary of the database), LSR (request missing info), LSU (send the info), LSAck (confirm receipt).

**LSA types:** 1 = router, 2 = network (made by the DR), 3 = summary (between areas, made by an ABR), 5 = external (made by an ASBR).

**Multi-area roles:** **ABR** = router with interfaces in more than one area. **ASBR** = router that injects external routes. All areas must connect to **area 0**.

**Why use areas:** smaller databases, less CPU, fewer updates, summarization.

---

## 10. Common problems

| Problem | Likely cause | What to check |
|---|---|---|
| No neighbor | Timers, area, subnet, authentication or network type mismatch | `show ip ospf interface` |
| Neighbor stuck in 2-Way | Normal between two DROTHER routers | |
| Neighbor stuck in ExStart | MTU mismatch | `show interfaces` |
| Route missing | `network` statement wrong or missing | `show ip protocols` |
| Default route missing on other routers | No `default-information originate` | `show ip route` on a neighbor |
| Wrong cost | Different reference bandwidth, or a `bandwidth` command on the port, or the port negotiated a lower speed | `show ip ospf interface`, `show interfaces` (look at `BW`) |
| Router ID didn't change | Process not restarted | `clear ip ospf process` |
| Command rejected with `^` | Typo, or wrong mode | Read the word under `^`, check the prompt |
