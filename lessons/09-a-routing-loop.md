---
title: A routing loop
section: Troubleshooting
learn: time exceeded from a router, the same packet crossing a link again and again with its TTL falling, and fixing a default route
lab: loop
host: LAB
---
# A routing loop

From the LAN, `ping 8.8.8.8` fails with "Time to live exceeded". R1
sends everything it does not know to R2, and R2 sends everything it does
not know back to R1. A packet bounces between them until its TTL runs
out. A capture shows it happening.

```
              +----+Gi0/0          Gi0/0+----+Gi0/2          Gi0/0+-----+
              | R1 |--------------------| R2 |--------------------| ISP |
              +----+                    +----+                    +-----+
                 |Gi0/1
                 |
                 |
                 |
                 |Gi0/1
             +-----+
             | SW1 |
             +-----+
                |
                |
     +----------+----------+
     |Fa0/1                |Fa0/2
     |                     |
  +-----+               +-----+
  | PC1 |               | PC2 |
  +-----+               +-----+


  R1    Gi0/0 10.0.12.1/30  Gi0/1 192.168.1.1/24
  R2    Gi0/0 10.0.12.2/30  Gi0/2 203.0.113.2/30
  ISP   Gi0/0 203.0.113.1/30  Lo0 8.8.8.8/32
  PC1    192.168.1.10/24  gw 192.168.1.1
  PC2    192.168.1.20/24  gw 192.168.1.1
```

> Each router takes one from the **TTL** and drops the packet at 0,
> sending **ICMP time exceeded** (type 11) back to the source. That is
> what stops a loop from carrying a packet forever, and what traceroute
> uses on purpose (it sends TTL 1, 2, 3... and lists who answers).
>
> | Seen | Means |
> |---|---|
> | time exceeded from a router, for a normal ping | a loop (or a very long path) |
> | the same packet (same id, same sequence) again on one link, TTL lower each time | the loop, and the link it is on |
> | traceroute's hops repeating: A, B, A, B | the two routers in it |

## Time exceeded
Capture ICMP on PC2's port, and on PC2 `ping -c 3 8.8.8.8`. Check it yourself: the replies are `Time-to-live exceeded` from a router (10.0.12.1 or 10.0.12.2), not echo replies from 8.8.8.8.

```hint
netsim capture start PC2 eth0 -f icmp, then netsim exec PC2 "ping -c 3 8.8.8.8".
```

```check
# why: PC2's capture should hold time exceeded from a router
cap PC2 eth0 | grep -q '10.0.12.[12] → 192.168.1.20 .*Time-to-live exceeded'
```

```solution
netsim capture start PC2 eth0 -f icmp
netsim exec PC2 "ping -c 3 8.8.8.8"
```

## The loop on the wire
Capture ICMP on R1's Gi0/0 (the link to R2) and ping once more from PC2. Check it yourself: the one echo request crosses the link dozens of times, its `ttl` one lower each time it comes back to R1.

> `netsim capture show R1 Gi0/0 -Y "ip.ttl==2"` shows the last laps. On a
> real link a loop like this also fills the link: every packet for an
> unknown destination crosses it about 60 times. `traceroute -n 8.8.8.8` on PC2
> shows the two routers taking turns.

```hint
netsim capture start R1 Gi0/0 -f icmp, then netsim exec PC2 "ping -c 1 8.8.8.8".
```

```check
# why: R1 Gi0/0's capture should hold the same request many times
[ "$(cap R1 Gi0/0 -Y icmp | grep -c 'Echo (ping) request')" -ge 20 ]
```

```solution
netsim capture start R1 Gi0/0 -f icmp
netsim exec PC2 "ping -c 1 8.8.8.8"
```

## Point R2 at the ISP
Replace R2's default route: `no ip route 0.0.0.0 0.0.0.0 10.0.12.1`, then `ip route 0.0.0.0 0.0.0.0 203.0.113.1`. Ping 8.8.8.8 from PC2 again. Check it yourself: PC2's capture has echo replies from 8.8.8.8, `ttl=253` (ISP's 255, less R2 and R1).

```hint
On R2: configure terminal, no ip route 0.0.0.0 0.0.0.0 10.0.12.1, ip route 0.0.0.0 0.0.0.0 203.0.113.1, end.
```

```check
# why: PC2 should get replies from 8.8.8.8
cap PC2 eth0 | grep -q '8.8.8.8 → 192.168.1.20 .*Echo (ping) reply'
```

```solution
netsim exec R2 "configure terminal" "no ip route 0.0.0.0 0.0.0.0 10.0.12.1" "ip route 0.0.0.0 0.0.0.0 203.0.113.1" "end"
netsim exec PC2 "ping -c 3 8.8.8.8"
```
