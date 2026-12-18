---
title: Refused, filtered, or silence
section: Troubleshooting
learn: what a closed port (TCP reset), an access list (ICMP administratively prohibited) and a silent drop (SYN retries) look like, and fixing the access list
lab: refused
host: LAB
---
# Refused, filtered, or silence

"I can't connect" has three different shapes on the wire, and each points
somewhere else. A capture of PC2's connection attempts to SRV1 shows all
three: a port nothing listens on, a port an access list blocks, and the
same block when the router stays quiet.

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

> | After the SYN | Means | Where to look |
> |---|---|---|
> | SYN-ACK | it works (if the application fails, look there) | the application |
> | RST from the server | the host is there, nothing listens on that port | the service: is it running, on that port? |
> | ICMP unreachable, code 13 | an access list or firewall said no, and said so | the device that sent the ICMP |
> | ICMP unreachable, code 1 or 0 | a router has no route | that router's table |
> | nothing; the SYN again after 1, 2, 4 seconds | dropped without a word | a firewall, or the path |
>
> Capture filter: `tcp or icmp` (the ICMP is part of the answer). curl
> says "Couldn't connect" in all three cases; the capture says which.

## A port nothing listens on
Capture `tcp or icmp` on PC2's eth0, and on PC2 `curl http://10.2.2.100:8080/`. Check it yourself: SRV1 answers the SYN with `[RST, ACK]`.

> SRV1 serves the web on 80 and 443, not 8080. Its TCP stack answers a
> SYN for a closed port with a **reset**: the host is up and reachable,
> the service is not there. (The SYNs before it, a second apart, are TCP
> trying again while R1 and R2 ARPed.)

```hint
netsim capture start PC2 eth0 -f "tcp or icmp", then netsim exec PC2 "curl http://10.2.2.100:8080/".
```

```check
# why: the capture should hold SRV1's reset for port 8080
cap PC2 eth0 | grep -q '10.2.2.100 → 192.168.1.20 .*8080 → .*\[RST, ACK\]'
```

```solution
netsim capture start PC2 eth0 -f "tcp or icmp"
netsim exec PC2 "curl http://10.2.2.100:8080/"
```

## A port an access list blocks
On PC2, `curl https://10.2.2.100/`. Check it yourself: the SYN to 443 is answered by ICMP `Destination unreachable (Communication administratively filtered)` from 10.0.12.2, which is R2, not SRV1.

> The answer comes from a router, so the SYN never reached SRV1: R2's
> access list FROM-LAN, inbound on Gi0/0, denies 443 to SRV1. `-V` shows
> it as `Type: 3`, `Code: 13`. (Windows reports it as "Destination net
> unreachable", Linux as "Packet filtered".)

```hint
netsim exec PC2 "curl https://10.2.2.100/"
```

```check
# why: the capture should hold R2's administratively-prohibited answer
cap PC2 eth0 -Y icmp | grep -q '10.0.12.2 → 192.168.1.20 .*administratively filtered'
```

```solution
netsim exec PC2 "curl https://10.2.2.100/"
```

## The same block, in silence
Make R2 keep quiet: `no ip unreachables` on Gi0/0, the interface the SYNs come in by. Then `curl https://10.2.2.100/` again on PC2. Check it yourself: no ICMP this time, only the SYN again and again, 1, 2, 4 and 8 seconds apart, until curl gives up.

> Many firewalls drop without answering, so a scan learns nothing. To the
> user it is the slow failure: a timeout instead of an error at once. In a
> capture it is unmistakable: the same SYN (same port numbers) repeated,
> each wait twice the last, and nothing back. Filter for it with
> `tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn`.

```hint
netsim console R2: configure terminal, interface g0/0, no ip unreachables, end. Then netsim exec PC2 "curl https://10.2.2.100/".
```

```check
# why: R2 should stay silent, and PC2's SYNs to 443 go on
on R2 'show running-config interface g0/0' | grep -q 'no ip unreachables' && [ "$(cap PC2 eth0 | grep -c '→ 443 \[SYN\]')" -ge 5 ]
```

```solution
netsim exec R2 "configure terminal" "interface GigabitEthernet0/0" "no ip unreachables" "end"
netsim exec PC2 "curl https://10.2.2.100/"
```

## Let HTTPS through
Remove the deny line from R2's access list FROM-LAN (`no deny tcp any host 10.2.2.100 eq 443` in `ip access-list extended FROM-LAN`), and put `ip unreachables` back on Gi0/0. Then `curl https://10.2.2.100/` on PC2. Check it yourself: SRV1 answers port 443's SYN with `[SYN, ACK]`.

> `show access-lists` shows each line's matches: the deny counted the
> blocked SYNs. After the fix, the handshake completes and the TLS hello
> follows (`-Y tls`).

```hint
On R2: configure terminal, ip access-list extended FROM-LAN, no deny tcp any host 10.2.2.100 eq 443, interface g0/0, ip unreachables, end.
```

```check
# why: SRV1 should answer HTTPS from PC2
! on R2 'show access-lists' | grep -q 'deny tcp any host 10.2.2.100 eq 443' && cap PC2 eth0 | grep -q '443 → .*\[SYN, ACK\]'
```

```solution
netsim exec R2 "configure terminal" "ip access-list extended FROM-LAN" "no deny tcp any host 10.2.2.100 eq 443" "interface GigabitEthernet0/0" "ip unreachables" "end"
netsim exec PC2 "curl https://10.2.2.100/"
```
