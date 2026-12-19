---
title: Replies that never come back
section: Troubleshooting
learn: capturing at the sender with tcpdump and near the receiver with Embedded Packet Capture to see which direction fails, and the return route
lab: one-way
host: LAB
---
# Replies that never come back

PC2 pings SRV1 and every ping times out. That says nothing about **which
way** fails: the request may never arrive, or it arrives and the reply is
lost on the way back. Routing is decided separately in each direction, so
a path can work one way only. A capture at the sender and one near the
receiver tell them apart in a minute.

```
              +----+Gi0/0          Gi0/0+----+
              | R1 |--------------------| R2 |
              +----+                    +----+
                 |Gi0/1                    |Gi0/1
                 |                         |
                 |                         |
                 |                         |
                 |Gi0/1                    |
             +-----+                       |          +------+
             | SW1 |                       +----------| SRV1 |
             +-----+                                  +------+
                |
                |
     +----------+----------+
     |Fa0/1                |Fa0/2
     |                     |
  +-----+               +-----+
  | PC1 |               | PC2 |
  +-----+               +-----+


  R1    Gi0/0 10.0.12.1/30  Gi0/1 192.168.1.1/24
  R2    Gi0/0 10.0.12.2/30  Gi0/1 10.2.2.1/24
  PC1    192.168.1.10/24  gw 192.168.1.1
  PC2    192.168.1.20/24  gw 192.168.1.1
  SRV1   10.2.2.100/24  gw 10.2.2.1
```

> | At the sender | Near the receiver | The fault is |
> |---|---|---|
> | requests, no replies | nothing | on the way there |
> | requests, no replies | requests and replies | on the way back |
> | requests, then ICMP unreachable from a router | | that router has no route, or an ACL (next lesson) |
> | requests, then time exceeded | | a routing loop (lesson 9) |

## At the sender
On PC2 (`netsim console PC2`): `sudo tcpdump -i eth0 -nn -w ping.pcap icmp &`, then `ping -c 3 10.2.2.100`, then `kill %1`. Check it yourself: `tcpdump -nn -r ping.pcap` has PC2's echo requests and no reply.

> The requests leave PC2. Nothing comes back, not even an ICMP error. That
> alone cannot say where they die.

```hint
On PC2: sudo tcpdump -i eth0 -nn -w ping.pcap icmp &, ping -c 3 10.2.2.100, kill %1.
```

```check
# why: PC2's ping.pcap should hold its requests and no reply (stop the capture with kill %1 first)
o=$(on PC2 'tcpdump -nn -r ping.pcap'); echo "$o" | grep -q 'ICMP echo request' && ! echo "$o" | grep -q 'echo reply'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w ping.pcap icmp &" "ping -c 3 10.2.2.100" "kill %1"
```

## Near the receiver
Log out of PC2, and capture on R2's interface toward SRV1: `netsim console R2`, `enable`, `monitor capture SRV interface g0/1 both`, `monitor capture SRV match any`, `monitor capture SRV start`. From the lab's shell, `netsim exec PC2 "ping -c 3 10.2.2.100"`. Check it yourself: `show monitor capture SRV buffer display-filter "icmp"` on R2 has the requests going to SRV1 and SRV1's replies coming back.

> SRV1 got the pings and answered every one. The requests found their
> way; the replies reach R2 and go no further. (tcpdump on SRV1 would show
> the same; the capture on its router also shows the reply arrive there.)
> Somewhere from R2 on, a device does not know how to reach
> 192.168.1.0/24.

```hint
On R2: enable, monitor capture SRV interface g0/1 both, monitor capture SRV match any, monitor capture SRV start. Then netsim exec PC2 "ping -c 3 10.2.2.100".
```

```check
# why: R2's capture should hold the requests to SRV1 and SRV1's replies
o=$(on R2 'show monitor capture SRV buffer display-filter "icmp"'); echo "$o" | grep -q 'Echo (ping) request' && echo "$o" | grep -q 'Echo (ping) reply'
```

```solution
netsim exec R2 "monitor capture SRV interface GigabitEthernet0/1 both" "monitor capture SRV match any" "monitor capture SRV start"
netsim exec PC2 "ping -c 3 10.2.2.100"
```

## The way back
Find the router that drops the replies (`show ip route` on R2: is 192.168.1.0/24 there?) and give it the route back: `ip route 192.168.1.0 255.255.255.0 10.0.12.1` on R2. Then on PC2 capture into `fixed.pcap` and ping again. Check it yourself: `tcpdump -nn -v -r fixed.pcap` has the replies, with `ttl 62`.

> The replies reach R2 (SRV1's gateway), and R2 has no route to
> 192.168.1.0/24: it knows only its own networks. R1 has a default route
> toward R2, so the requests got there; nobody told R2 the way back. Every
> route needs its return.

```hint
On R2: configure terminal, ip route 192.168.1.0 255.255.255.0 10.0.12.1, end. Then on PC2: sudo tcpdump -i eth0 -nn -w fixed.pcap icmp &, ping -c 3 10.2.2.100, kill %1.
```

```check
# why: PC2 should get SRV1's replies
on R2 'show ip route' | grep -q '192.168.1.0/24' && on PC2 'tcpdump -nn -v -r fixed.pcap' | grep -q 'ttl 62' && on PC2 'tcpdump -nn -r fixed.pcap' | grep -q 'ICMP echo reply'
```

```solution
netsim exec R2 "configure terminal" "ip route 192.168.1.0 255.255.255.0 10.0.12.1" "end"
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w fixed.pcap icmp &" "ping -c 3 10.2.2.100" "kill %1"
```
