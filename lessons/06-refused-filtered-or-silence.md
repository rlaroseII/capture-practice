---
title: Refused, filtered, or silence
section: Troubleshooting
learn: what a closed port (TCP reset), an access list (ICMP administratively prohibited) and a silent drop (SYN retries) look like in tcpdump, and fixing the access list
lab: refused
host: LAB
---
# Refused, filtered, or silence

"I can't connect" has three different shapes on the wire, and each points
somewhere else. tcpdump on PC2, while it connects to SRV1, shows all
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
> | `Flags [S.]` (SYN-ACK) | it works (if the application fails, look there) | the application |
> | `Flags [R.]` from the server | the host is there, nothing listens on that port | the service: is it running, on that port? |
> | `ICMP host ... unreachable - admin prohibited filter` | an access list or firewall said no, and said so | the device that sent the ICMP |
> | `ICMP net ... unreachable` | a router has no route | that router's table |
> | nothing; the same `[S]` again after 1, 2, 4 seconds | dropped without a word | a firewall, or the path |
>
> Capture filter: `tcp or icmp` (the ICMP is part of the answer). curl
> says "Couldn't connect" in all three cases; the capture says which.

## A port nothing listens on
On PC2 (`netsim console PC2`): `sudo tcpdump -i eth0 -nn -w 8080.pcap tcp or icmp &`, then `curl http://10.2.2.100:8080/`, then `kill %1`. Check it yourself: `tcpdump -nn -r 8080.pcap` has SRV1 answering the SYN with `Flags [R.]`.

> SRV1 serves the web on 80 and 443, not 8080. Its TCP stack answers a
> SYN for a closed port with a **reset**: the host is up and reachable,
> the service is not there. (The SYNs before it, a second apart, are TCP
> trying again while R1 and R2 ARPed.)

```hint
On PC2: sudo tcpdump -i eth0 -nn -w 8080.pcap tcp or icmp &, curl http://10.2.2.100:8080/, kill %1.
```

```check
# why: PC2's 8080.pcap should hold SRV1's reset (stop the capture with kill %1 first)
on PC2 'tcpdump -nn -r 8080.pcap' | grep -q '10.2.2.100.8080 > 192.168.1.20.[0-9]*: Flags \[R\.\]'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w 8080.pcap tcp or icmp &" "curl http://10.2.2.100:8080/" "kill %1"
```

## A port an access list blocks
Capture into `https.pcap` the same way, and `curl https://10.2.2.100/`. Check it yourself: the SYN to 443 is answered by `ICMP host 10.2.2.100 unreachable - admin prohibited filter` from 10.0.12.2, which is R2, not SRV1.

> The answer comes from a router, so the SYN never reached SRV1: R2's
> access list FROM-LAN, inbound on Gi0/0, denies 443 to SRV1. It is ICMP
> type 3, code 13 (`tshark -r https.pcap -V` shows both). Linux's ping
> calls it "Packet filtered"; Windows says "Destination net unreachable".

```hint
On PC2: sudo tcpdump -i eth0 -nn -w https.pcap tcp or icmp &, curl https://10.2.2.100/, kill %1.
```

```check
# why: PC2's https.pcap should hold R2's administratively-prohibited answer
on PC2 'tcpdump -nn -r https.pcap' | grep -q '10.0.12.2 > 192.168.1.20: ICMP host 10.2.2.100 unreachable - admin prohibited filter'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w https.pcap tcp or icmp &" "curl https://10.2.2.100/" "kill %1"
```

## The same block, in silence
Make R2 keep quiet: `no ip unreachables` on Gi0/0, the interface the SYNs come in by. Then on PC2 capture into `silent.pcap` and `curl https://10.2.2.100/` again. Check it yourself: no ICMP this time, only the same `Flags [S]` again and again, 1, 2, 4 and 8 seconds apart, until curl gives up.

> Many firewalls drop without answering, so a scan learns nothing. To the
> user it is the slow failure: a timeout instead of an error at once. In a
> capture it is unmistakable: the same SYN (same ports, same `seq`)
> repeated, each wait twice the last, and nothing back. The timestamps on
> tcpdump's lines show the waits.

```hint
On R2: configure terminal, interface g0/0, no ip unreachables, end. Then on PC2: sudo tcpdump -i eth0 -nn -w silent.pcap tcp or icmp &, curl https://10.2.2.100/, kill %1.
```

```check
# why: R2 should stay silent, and PC2's SYNs to 443 go on
on R2 'show running-config interface g0/0' | grep -q 'no ip unreachables' && [ "$(on PC2 'tcpdump -nn -r silent.pcap' | grep -c '10.2.2.100.443: Flags \[S\]')" -ge 5 ] && ! on PC2 'tcpdump -nn -r silent.pcap' | grep -q ICMP
```

```solution
netsim exec R2 "configure terminal" "interface GigabitEthernet0/0" "no ip unreachables" "end"
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w silent.pcap tcp or icmp &" "curl https://10.2.2.100/" "kill %1"
```

## Let HTTPS through
Remove the deny line from R2's access list FROM-LAN (`no deny tcp any host 10.2.2.100 eq 443` in `ip access-list extended FROM-LAN`), and put `ip unreachables` back on Gi0/0. Then on PC2 capture into `ok.pcap` and `curl https://10.2.2.100/`. Check it yourself: SRV1 answers port 443's SYN with `Flags [S.]`.

> `show access-lists` shows each line's matches: the deny counted the
> blocked SYNs. After the fix the handshake completes and TLS's hellos
> follow (`tshark -r ok.pcap -Y tls`).

```hint
On R2: configure terminal, ip access-list extended FROM-LAN, no deny tcp any host 10.2.2.100 eq 443, interface g0/0, ip unreachables, end.
```

```check
# why: SRV1 should answer HTTPS from PC2
! on R2 'show access-lists' | grep -q 'deny tcp any host 10.2.2.100 eq 443' && on PC2 'tcpdump -nn -r ok.pcap' | grep -q '10.2.2.100.443 > 192.168.1.20.[0-9]*: Flags \[S\.\]'
```

```solution
netsim exec R2 "configure terminal" "ip access-list extended FROM-LAN" "no deny tcp any host 10.2.2.100 eq 443" "interface GigabitEthernet0/0" "ip unreachables" "end"
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w ok.pcap tcp or icmp &" "curl https://10.2.2.100/" "kill %1"
```
