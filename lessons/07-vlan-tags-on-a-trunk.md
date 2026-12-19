---
title: VLAN tags on a trunk
section: Troubleshooting
learn: 802.1Q tags on a trunk, where you must capture to see them (a tap or a SPAN port, never the PC), ARP requests no one answers, and a VLAN missing from the trunk's allowed list
lab: vlans
host: LAB
---
# VLAN tags on a trunk

R1 routes between VLAN 10 and VLAN 20 over one link to SW1 (a router on a
stick). PC1, in VLAN 10, reaches its gateway; PC2, in VLAN 20, cannot even
reach 192.168.20.1. A capture on the trunk shows which VLANs cross it, by
their **802.1Q tags**. tcpdump on PC2 never sees a tag: to see them you
need a copy of the trunk's own frames, from a **tap** on the cable or a
**SPAN** port on the switch with a laptop on it. Here the lab's shell is
that laptop: `netsim capture start SW1 Gi0/1` taps the trunk.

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
>
> | In the lab's shell | Does |
> |---|---|
> | `netsim capture start SW1 Gi0/1` | tap the trunk, both ways (`-f "vlan 20"`: keep only that) |
> | `netsim capture show SW1 Gi0/1 -Y "vlan.id==10"` | read it, as tshark would (`-V`: every field) |
> | `netsim capture save captures/trunk.pcap SW1 Gi0/1` | a file for Wireshark |
>
> On a real 2960 the copy is a SPAN session: `monitor session 1 source
> interface Gi0/1 both` and `monitor session 1 destination interface
> Fa0/24`, and `sudo tcpdump -i eth0 -nn -e vlan` on the laptop plugged
> into Fa0/24 (`-e` prints the tags). netsim has no SPAN; its tap is the
> same view.
>
> | Seen | Means |
> |---|---|
> | ARP requests from the PC, no reply | the gateway never got them: VLAN, trunk, or the gateway's interface |
> | the requests on the trunk, tagged, no reply | the router side: subinterface, encapsulation's VLAN |
> | nothing on the trunk for that VLAN | the switch does not send it there: allowed list, VLAN missing, port's VLAN |

## Tags on the trunk
In the lab's shell, tap SW1's Gi0/1 (the trunk to R1): `netsim capture start SW1 Gi0/1`. Have PC1 ping its gateway: `netsim exec PC1 "ping 192.168.10.1"`. Check it yourself: `netsim capture show SW1 Gi0/1 -Y "vlan.id==10 && icmp"` has the echo request and reply; `-V` shows `802.1Q Virtual LAN, PRI: 0, DEI: 0, ID: 10`.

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
Now from PC2's side: on PC2 (`netsim console PC2`), `sudo tcpdump -i eth0 -nn -e -w arp.pcap arp &`, then `ping -c 2 192.168.20.1`, then `kill %1`. Check it yourself: `tcpdump -nn -e -r arp.pcap` has PC2's `Request who-has 192.168.20.1` and no reply, with no tag on it; and in the lab's shell, `netsim capture show SW1 Gi0/1 -Y "vlan.id==20"` has nothing.

> PC2 never gets as far as a ping: its ARP for the gateway goes
> unanswered. Its own capture has no tag (`ethertype ARP`, not `802.1Q`):
> the tag is added by the switch, on the trunk. The trunk shows why there
> is no answer: no frame of VLAN 20 crosses it. `show interfaces trunk`
> on SW1 says which VLANs the trunk allows: only 10.

```hint
On PC2: sudo tcpdump -i eth0 -nn -e -w arp.pcap arp &, ping -c 2 192.168.20.1, kill %1.
```

```check
# why: PC2's ARP should go unanswered and VLAN 20 be absent from the trunk
o=$(on PC2 'tcpdump -nn -e -r arp.pcap'); echo "$o" | grep -q 'Request who-has 192.168.20.1' && ! echo "$o" | grep -q 'Reply\|802.1Q' && cap SW1 Gi0/1 -Y "vlan.id==20" | grep -q 'no frames'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -e -w arp.pcap arp &" "ping -c 2 192.168.20.1" "kill %1"
```

## Allow VLAN 20
Add VLAN 20 to the trunk's allowed list (`switchport trunk allowed vlan add 20` on SW1's Gi0/1; without `add` it would replace the list), and ping again from PC2. Check it yourself: the trunk's capture has VLAN 20's echo reply.

```hint
netsim console SW1: enable, configure terminal, interface g0/1, switchport trunk allowed vlan add 20, end. Then ping 192.168.20.1 from PC2.
```

```check
# why: VLAN 20 should cross the trunk, both ways
cap SW1 Gi0/1 -Y "vlan.id==20 && icmp" | grep -q 'Echo (ping) reply'
```

```solution
netsim exec SW1 "configure terminal" "interface GigabitEthernet0/1" "switchport trunk allowed vlan add 20" "end"
netsim exec PC2 "ping -c 2 192.168.20.1"
```
