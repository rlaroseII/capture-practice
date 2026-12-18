---
title: Replies that never come back
section: Troubleshooting
learn: capturing at both ends of a path to see which direction fails, reading where a reply is lost, and the return route
lab: one-way
host: LAB
---
# Replies that never come back

PC1 pings SRV1 and every ping times out. That says nothing about
**which way** fails: the request may never arrive, or it arrives and the
reply is lost on the way back. Routing is decided separately in each
direction, so a path can work one way only. A capture at each end tells
them apart in a minute.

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

> | At the sender | At the receiver | The fault is |
> |---|---|---|
> | requests, no replies | nothing | on the way there |
> | requests, no replies | requests and replies | on the way back |
> | requests, then ICMP unreachable from a router | | that router has no route, or an ACL (next lesson) |
> | requests, then time exceeded | | a routing loop (lesson 9) |

## Capture at both ends
Capture on PC1's eth0 and on SRV1's eth0 (two captures at once), and have PC1 ping SRV1. Check it yourself: `netsim capture show SRV1 eth0` has the requests arriving and SRV1's replies leaving; `netsim capture show PC1 eth0` has only the requests.

> SRV1 got the pings and answered every one. The requests found their
> way; the replies did not. Somewhere between SRV1 and PC1 a device does
> not know how to reach 192.168.1.0/24.

```hint
netsim capture start PC1 eth0, netsim capture start SRV1 eth0, then netsim exec PC1 "ping 10.2.2.100".
```

```check
# why: SRV1 should answer while PC1 gets no reply
cap SRV1 eth0 -Y icmp | grep -q 'Echo (ping) reply' && cap PC1 eth0 -Y icmp | grep -q 'Echo (ping) request' && ! cap PC1 eth0 -Y icmp | grep -q 'Echo (ping) reply'
```

```solution
netsim capture start PC1 eth0
netsim capture start SRV1 eth0
netsim exec PC1 "ping 10.2.2.100"
```

## The way back
Find the router that drops the replies (`show ip route` on R2: is 192.168.1.0/24 there?) and give it the route back: `ip route 192.168.1.0 255.255.255.0 10.0.12.1` on R2. Ping again. Check it yourself: PC1's capture has the replies, with `ttl=62`.

> The replies reach R2 (SRV1's gateway), and R2 has no route to
> 192.168.1.0/24: it knows only its own networks. R1 has a default route
> toward R2, so the requests got there; nobody told R2 the way back.
> Every route needs its return.

```hint
netsim console R2, then: configure terminal, ip route 192.168.1.0 255.255.255.0 10.0.12.1, end.
```

```check
# why: PC1 should get SRV1's replies
on R2 'show ip route' | grep -q '192.168.1.0/24' && cap PC1 eth0 -Y icmp | grep -q 'Echo (ping) reply'
```

```solution
netsim exec R2 "configure terminal" "ip route 192.168.1.0 255.255.255.0 10.0.12.1" "end"
netsim exec PC1 "ping 10.2.2.100"
```
