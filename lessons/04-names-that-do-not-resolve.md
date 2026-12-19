---
title: Names that do not resolve
section: Troubleshooting
learn: a DNS question with no answer against one answered "no such name", where a Linux machine sends its questions (resolvectl, not resolv.conf), asking a server by hand, and fixing the client's DNS server
lab: dns-wrong
host: LAB
---
# Names that do not resolve

On PC2, `dig www.example.com` says "no servers could be reached", but
`ping 10.2.2.100` works. The network is fine; names are not. A capture of
DNS (port 53) on PC2 tells two very different failures apart: a question
that gets **no answer**, and one answered **"no such name"**.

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

> | On the wire | Means | Look at |
> |---|---|---|
> | questions, asked again, no answer | nothing answers at that address: wrong server, server down, or blocked on the way | the client's DNS server, the path to it |
> | an answer `NXDomain` | the server answered: that name does not exist | the name, the zone |
> | an answer `0/1/0`, no records | the name exists, but not with that type of record | the record type (A, AAAA, MX) |
> | a quick answer, then a slow connection | DNS is fine | the connection itself |

## The question nobody answers
On PC2 (`netsim console PC2`): `sudo tcpdump -i eth0 -nn -w dns.pcap port 53 &`, then `dig www.example.com`, then `kill %1`. Check it yourself: `tcpdump -nn -r dns.pcap` has PC2's question for www.example.com, sent to 10.2.2.53 again and again, and no answer.

> The questions go to the DNS server PC2 was given: 10.2.2.53, where
> nothing listens (SRV1 is .100). `resolvectl` says so: `Current DNS
> Server: 10.2.2.53`. `cat /etc/resolv.conf` would only say `nameserver
> 127.0.0.53`: on a systemd machine that is systemd-resolved on the
> machine itself, which asks the real server. A capture on eth0 shows
> where the question really goes.

```hint
On PC2: sudo tcpdump -i eth0 -nn -w dns.pcap port 53 &, dig www.example.com, kill %1.
```

```check
# why: PC2's dns.pcap should hold questions to 10.2.2.53 and no answer (stop the capture with kill %1 first)
o=$(on PC2 'tcpdump -nn -r dns.pcap'); echo "$o" | grep -q '> 10.2.2.53.53: .* A? www.example.com.' && ! echo "$o" | grep -q ' > 192.168.1.20'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w dns.pcap port 53 &" "dig www.example.com" "kill %1"
```

## Ask the right server by hand
Capture again, into `byhand.pcap`, and ask SRV1 itself: `dig @10.2.2.100 www.example.com`. Check it yourself: `tcpdump -nn -r byhand.pcap` has the answer, from 10.2.2.100.

> Asking a server by name (`dig @SERVER NAME`, `nslookup NAME SERVER`)
> skips the client's settings: if this works and the plain lookup does
> not, the network and the server are fine and the client is asking the
> wrong place.

```hint
On PC2: sudo tcpdump -i eth0 -nn -w byhand.pcap port 53 &, dig @10.2.2.100 www.example.com, kill %1.
```

```check
# why: PC2's byhand.pcap should hold an answer from 10.2.2.100
on PC2 'tcpdump -nn -r byhand.pcap' | grep -q '10.2.2.100.53 > 192.168.1.20.* 2/0/0'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w byhand.pcap port 53 &" "dig @10.2.2.100 www.example.com" "kill %1"
```

## Fix PC2's DNS server
Point PC2 at SRV1: `sudo resolvectl dns eth0 10.2.2.100`. Check it yourself: `resolvectl` says `Current DNS Server: 10.2.2.100`, and `dig +short www.example.com` answers 10.2.2.100.

> `resolvectl dns` changes it until the link is set up again. To keep
> it, change where it comes from: NetworkManager (`nmcli connection
> modify eth0 ipv4.dns 10.2.2.100`), or, on most networks, DHCP (the
> `dns-server` in the pool), so the fix is in one place, not on each
> machine.

```hint
On PC2: sudo resolvectl dns eth0 10.2.2.100
```

```check
# why: PC2 should use 10.2.2.100 for DNS, and get answers
on PC2 'resolvectl' | grep -q 'Current DNS Server: 10.2.2.100' && on PC2 'dig +short www.example.com' | grep -q '^10.2.2.100$'
```

```solution
netsim exec PC2 "sudo resolvectl dns eth0 10.2.2.100"
```

## A name that does not exist
Capture into `nx.pcap`, and look up a name that is not there: `dig nope.example.com`. Check it yourself: `tcpdump -nn -r nx.pcap` has an answer that says `NXDomain`.

> This time the server answered at once: the name does not exist. No
> amount of network troubleshooting fixes that; the name, or its record,
> is what is wrong. Wireshark's display filter for it is
> `dns.flags.rcode == 3` (`tshark -r nx.pcap -Y "dns.flags.rcode == 3"`).

```hint
On PC2: sudo tcpdump -i eth0 -nn -w nx.pcap port 53 &, dig nope.example.com, kill %1.
```

```check
# why: PC2's nx.pcap should hold a "no such name" answer
on PC2 'tcpdump -nn -r nx.pcap' | grep -q 'NXDomain'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w nx.pcap port 53 &" "dig nope.example.com" "kill %1"
```
