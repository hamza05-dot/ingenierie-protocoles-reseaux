# OSPF cheat sheet

## Modes

```
R>                      user EXEC
R# (en)                 privileged EXEC: show, ping, copy, clear
R(config)# (conf t)     global config
R(config-router)#       router ospf <id>
R(config-if)#           interface <name>
```

`exit` goes back one level, `end` goes straight to `#`, and `no <cmd>` removes a command.

## Configuration

**Global config**

```
router ospf 10                      # process ID is local, it doesn't have to match
interface g0/0/0
ip route 0.0.0.0 0.0.0.0 s0/1/1     # default route (exit interface or next hop)
```

**Router config**

```
network 10.0.0.0 0.0.0.3 area 0     # network address + wildcard mask
router-id 1.1.1.1
passive-interface g0/0/0            # no hellos sent, network still advertised
passive-interface default           # all passive
no passive-interface s0/1/0         # except this one
default-information originate       # advertise default route (on the router that has it)
auto-cost reference-bandwidth 10000 # in Mbps, same on ALL routers
maximum-paths 4
```

**Interface config**

```
ip ospf 10 area 0                   # enable OSPF directly on the interface
ip ospf priority 255                # DR election (0 = never DR)
ip ospf cost 50
ip ospf hello-interval 20
ip ospf dead-interval 80
ip ospf network point-to-point      # skips the DR/BDR election
bandwidth 1000                      # in Kbps, affects the cost
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 <key>
```

**Privileged EXEC**

```
copy running-config startup-config
clear ip ospf process               # needed after changing router-id
```

## Verification (all in `#`)

```
show ip ospf neighbor
show ip ospf interface [name]
show ip ospf interface brief
show ip protocols
show ip route
show ip route ospf
show running-config | section ospf
show ip ospf database
```

## Formulas and rules

**Wildcard mask** = 255.255.255.255 minus the subnet mask.

| Prefix | /30 | /29 | /28 | /27 | /26 | /25 | /24 |
|---|---|---|---|---|---|---|---|
| Wildcard | 0.0.0.3 | 0.0.0.7 | 0.0.0.15 | 0.0.0.31 | 0.0.0.63 | 0.0.0.127 | 0.0.0.255 |

**Cost** = reference bandwidth ÷ interface bandwidth. The default reference is 100 Mbps.

| Link | Default reference (100) | Reference 10000 |
|---|---|---|
| Ethernet 10 Mbps | 10 | 1000 |
| FastEthernet 100 Mbps | 1 | 100 |
| Gigabit 1000 Mbps | 1 | 10 |
| Serial T1 1.544 Mbps | 64 | 6476 |

A path's metric is the sum of the costs of the outgoing interfaces.

**Neighbors form only if these match:** area, subnet, Hello/Dead timers, authentication, and the network type.

**Timers:** broadcast and point-to-point links use Hello 10 and Dead 40 (Dead is 4 times Hello). Non-broadcast links use 30 and 120.

**Neighbor states:** Down → Init → 2-Way → ExStart → Exchange → Loading → Full.

**DR/BDR**

- Elected only on multi-access broadcast networks, never on point-to-point links.
- Winner: highest priority, then highest router ID.
- It is not pre-emptive: a new router doesn't replace an existing DR.
- Other routers are DROTHER and stay at 2-Way with each other, and FULL only with the DR and BDR.
- Multicast addresses: 224.0.0.5 (all OSPF routers), 224.0.0.6 (DR and BDR).

**Router ID selection:** manual `router-id`, then the highest loopback IP, then the highest active interface IP.

**Routing table codes**

- `O` is OSPF, `O IA` is inter-area, and `O*E2` is an external default route.
- `S*` is a static default and `C` is connected.
- Administrative distance: OSPF 110, static 1, connected 0.

## Typical problems and fixes

| Problem | Likely cause | Check |
|---|---|---|
| No neighbor | Timers, area, subnet or authentication mismatch | `show ip ospf interface` |
| Stuck in 2-Way | Normal between two DROTHER routers | |
| Stuck in ExStart | MTU mismatch | `show interfaces` |
| Route missing | `network` statement wrong or missing | `show ip protocols` |
| Default route not on other routers | Missing `default-information originate` | `show ip route` on a neighbor |
| Wrong cost | Reference bandwidth differs, or `bandwidth` set on the port | `show ip ospf interface` |
| Router ID didn't change | Process not restarted | `clear ip ospf process` |
