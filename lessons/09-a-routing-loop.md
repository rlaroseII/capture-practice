---
title: A routing loop
section: Troubleshooting
learn: time exceeded from a router in tcpdump -v, the same packet crossing a link again and again with its TTL falling (Embedded Packet Capture), and fixing a default route
lab: loop
host: LAB
---
# A routing loop

From the LAN, `ping 8.8.8.8` fails with "Time to live exceeded". R1
sends everything it does not know to R2, and R2 sends everything it does
not know back to R1. A packet bounces between them until its TTL runs
out. tcpdump on a client shows the symptom, and a capture on the link
between the two routers shows it happening.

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
On PC2 (`netsim console PC2`): `sudo tcpdump -i eth0 -nn -v -w loop.pcap icmp &`, then `ping -c 3 8.8.8.8`, then `kill %1`. Check it yourself: `tcpdump -nn -v -r loop.pcap` has, for each request, `ICMP time exceeded in-transit` from a router (10.0.12.1 or 10.0.12.2), not an echo reply from 8.8.8.8.

> `-v` shows each packet's TTL: PC2's requests leave with `ttl 64`; the
> time exceeded comes from R2, `ttl 254` (IOS's 255, less R1). The packet
> it reports on is inside it: `tshark -r loop.pcap -V` shows the original
> header, with TTL 1 on arrival.

```hint
On PC2: sudo tcpdump -i eth0 -nn -v -w loop.pcap icmp &, ping -c 3 8.8.8.8, kill %1.
```

```check
# why: PC2's loop.pcap should hold time exceeded from a router (stop the capture with kill %1 first)
on PC2 'tcpdump -nn -r loop.pcap' | grep -q '10.0.12.[12] > 192.168.1.20: ICMP time exceeded in-transit'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -v -w loop.pcap icmp &" "ping -c 3 8.8.8.8" "kill %1"
```

## The loop on the wire
Log out of PC2, and capture on R1's Gi0/0, the link to R2: `netsim console R1`, `enable`, `monitor capture LOOP interface g0/0 both`, `monitor capture LOOP match any`, `monitor capture LOOP start`. From the lab's shell, `netsim exec PC2 "ping -c 1 8.8.8.8"`. Check it yourself: `show monitor capture LOOP buffer brief` on R1 has the one echo request crossing the link dozens of times.

> `show monitor capture LOOP buffer display-filter "ip.ttl==2"` shows the
> last laps, `detailed` each lap's TTL. On a real link a loop like this
> also fills the link: every packet for an unknown destination crosses it
> about 60 times. `traceroute -n 8.8.8.8` on PC2 shows the two routers
> taking turns.

```hint
On R1: enable, monitor capture LOOP interface g0/0 both, monitor capture LOOP match any, monitor capture LOOP start. Then netsim exec PC2 "ping -c 1 8.8.8.8".
```

```check
# why: R1's capture on Gi0/0 should hold the same request many times
[ "$(on R1 'show monitor capture LOOP buffer display-filter "icmp"' | grep -c 'Echo (ping) request')" -ge 20 ]
```

```solution
netsim exec R1 "monitor capture LOOP interface GigabitEthernet0/0 both" "monitor capture LOOP match any" "monitor capture LOOP start"
netsim exec PC2 "ping -c 1 8.8.8.8"
```

## Point R2 at the ISP
Replace R2's default route: `no ip route 0.0.0.0 0.0.0.0 10.0.12.1`, then `ip route 0.0.0.0 0.0.0.0 203.0.113.1`. On PC2, capture into `fixed.pcap` and ping 8.8.8.8 again. Check it yourself: `tcpdump -nn -v -r fixed.pcap` has echo replies from 8.8.8.8 with `ttl 253` (ISP's 255, less R2 and R1).

```hint
On R2: enable, configure terminal, no ip route 0.0.0.0 0.0.0.0 10.0.12.1, ip route 0.0.0.0 0.0.0.0 203.0.113.1, end. Then on PC2: sudo tcpdump -i eth0 -nn -v -w fixed.pcap icmp &, ping -c 3 8.8.8.8, kill %1.
```

```check
# why: PC2 should get replies from 8.8.8.8
on PC2 'tcpdump -nn -r fixed.pcap' | grep -q '8.8.8.8 > 192.168.1.20: ICMP echo reply'
```

```solution
netsim exec R2 "configure terminal" "no ip route 0.0.0.0 0.0.0.0 10.0.12.1" "ip route 0.0.0.0 0.0.0.0 203.0.113.1" "end"
netsim exec PC2 "sudo tcpdump -i eth0 -nn -v -w fixed.pcap icmp &" "ping -c 3 8.8.8.8" "kill %1"
```
