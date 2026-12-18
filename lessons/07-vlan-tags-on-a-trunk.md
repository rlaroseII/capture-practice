---
title: VLAN tags on a trunk
section: Troubleshooting
learn: 802.1Q tags on a trunk, a VLAN missing from the trunk's allowed list, ARP requests no one answers, and capturing on an access port against a trunk
lab: vlans
host: LAB
---
# VLAN tags on a trunk

R1 routes between VLAN 10 and VLAN 20 over one link to SW1 (a router on a
stick). PC1, in VLAN 10, reaches its gateway; PC2, in VLAN 20, cannot
even reach 192.168.20.1. A capture on the trunk shows which VLANs cross
it, by their **802.1Q tags**.

```
                     +----+
                     | R1 |
                     +----+
                        |Gi0/0
                        |
                        |
                        |
                        |Gi0/1
                    +-----+
                    | SW1 |
                    +-----+
                       |
                       |
         +-------------+-------------+
         |Fa0/1                      |Fa0/2
         |                           |
      +-----+                     +-----+
      | PC1 |                     | PC2 |
      +-----+                     +-----+


  R1    Gi0/0.10 192.168.10.1/24  Gi0/0.20 192.168.20.1/24
  PC1    192.168.10.10/24  gw 192.168.10.1
  PC2    192.168.20.20/24  gw 192.168.20.1
```

> On an **access port** frames have no tag: the switch knows the VLAN from
> the port. On a **trunk** each frame carries a 4-byte 802.1Q tag with its
> VLAN ID (the native VLAN's go untagged). Capture filter `vlan` keeps
> tagged frames, `vlan 20` one VLAN's; display filter `vlan.id == 20`.
> A capture on a PC sees no tags, ever: only a capture on the trunk does.
>
> | Seen | Means |
> |---|---|
> | ARP requests from the PC, no reply | the gateway never got them: VLAN, trunk, or the gateway's interface |
> | the requests on the trunk, tagged, no reply | the router side: subinterface, encapsulation's VLAN |
> | nothing on the trunk for that VLAN | the switch does not send it there: allowed list, VLAN missing, port's VLAN |

## Tags on the trunk
Capture on SW1's Gi0/1 (the trunk to R1), and have PC1 ping 192.168.10.1. Check it yourself: `netsim capture show SW1 Gi0/1 -Y "vlan.id==10 && icmp"` has the echo request and reply; `-V` shows `802.1Q Virtual LAN, PRI: 0, DEI: 0, ID: 10`.

```hint
netsim capture start SW1 Gi0/1, then netsim exec PC1 "ping 192.168.10.1".
```

```check
# why: the trunk's capture should hold VLAN 10's ping and its reply
cap SW1 Gi0/1 -Y "vlan.id==10 && icmp" | grep -q 'Echo (ping) reply'
```

```solution
netsim capture start SW1 Gi0/1
netsim exec PC1 "ping 192.168.10.1"
```

## The VLAN that never reaches the trunk
Capture on SW1's Fa0/2 (PC2's port) too, and on PC2 `ping -c 2 192.168.20.1`. Check it yourself: Fa0/2's capture has PC2's `Who has 192.168.20.1?` and no answer, and the trunk's capture has nothing in VLAN 20.

> PC2 never gets as far as a ping: its ARP for the gateway goes
> unanswered. The trunk shows why: no frame of VLAN 20 crosses it. `show
> interfaces trunk` on SW1 says which VLANs the trunk allows: only 10.

```hint
netsim capture start SW1 Fa0/2, then netsim exec PC2 "ping -c 2 192.168.20.1".
```

```check
# why: PC2's ARP should go unanswered and VLAN 20 be absent from the trunk
o=$(cap SW1 Fa0/2 -Y arp); echo "$o" | grep -q 'Who has 192.168.20.1' && ! echo "$o" | grep -q 'is at' && cap SW1 Gi0/1 -Y "vlan.id==20" | grep -q 'no frames'
```

```solution
netsim capture start SW1 Fa0/2
netsim exec PC2 "ping -c 2 192.168.20.1"
```

## Allow VLAN 20
Add VLAN 20 to the trunk's allowed list (`switchport trunk allowed vlan add 20` on SW1's Gi0/1; without `add` it would replace the list), and ping again from PC2. Check it yourself: the trunk's capture has VLAN 20's echo reply.

```hint
netsim console SW1: configure terminal, interface g0/1, switchport trunk allowed vlan add 20, end.
```

```check
# why: VLAN 20 should cross the trunk, both ways
cap SW1 Gi0/1 -Y "vlan.id==20 && icmp" | grep -q 'Echo (ping) reply'
```

```solution
netsim exec SW1 "configure terminal" "interface GigabitEthernet0/1" "switchport trunk allowed vlan add 20" "end"
netsim exec PC2 "ping -c 2 192.168.20.1"
```
