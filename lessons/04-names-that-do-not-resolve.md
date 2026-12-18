---
title: Names that do not resolve
section: Troubleshooting
learn: a DNS question with no answer against one answered "no such name", asking a server by hand, and fixing a client's DNS server
lab: dns-wrong
host: LAB
---
# Names that do not resolve

On PC1, `ping www.example.com` says it "could not find host", but `ping
10.2.2.100` works. The network is fine; names are not. A capture of
DNS (port 53) tells two very different failures apart: a question that
gets **no answer**, and one answered **"no such name"**.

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
> | queries, retried, no response | nothing answers at that address: wrong server, server down, or blocked on the way | the client's DNS server, the path to it |
> | a response `No such name` (NXDOMAIN) | the server answered: that name does not exist | the name, the zone |
> | a response with no answers | the name exists, but not with that type of record | the record type (A, AAAA, MX) |
> | a quick answer, then a slow connection | DNS is fine | the connection itself |

## The question nobody answers
Capture DNS on PC1's port, and on PC1 `ping www.example.com`. Check it yourself: the capture has PC1's queries for www.example.com, sent to 10.2.2.53, and no response.

> The destination of the query is the DNS server PC1 was given: here
> 10.2.2.53, where nothing listens (SRV1 is .100). PC1 asks again and
> again; `ipconfig /all` on PC1 shows the server it uses.

```hint
netsim capture start PC1 eth0 -f "port 53", then netsim exec PC1 "ping www.example.com".
```

```check
# why: the capture should hold queries to 10.2.2.53 and no response
o=$(cap PC1 eth0 -Y dns); echo "$o" | grep -q '192.168.1.10 → 10.2.2.53 .*Standard query' && ! echo "$o" | grep -q 'query response'
```

```solution
netsim capture start PC1 eth0 -f "port 53"
netsim exec PC1 "ping www.example.com"
```

## Ask the right server by hand
On PC1, ask SRV1 itself: `nslookup www.example.com 10.2.2.100`. Check it yourself: the capture now has a `Standard query response` from 10.2.2.100 with the answer.

> Asking a server by name (`nslookup NAME SERVER`, `dig @SERVER NAME`)
> skips the client's settings: if this works and the plain lookup does
> not, the network and the server are fine and the client is asking the
> wrong place.

```hint
netsim exec PC1 "nslookup www.example.com 10.2.2.100"
```

```check
# why: the capture should hold an answer from 10.2.2.100
cap PC1 eth0 -Y dns | grep -q '10.2.2.100 → 192.168.1.10 .*Standard query response'
```

```solution
netsim exec PC1 "nslookup www.example.com 10.2.2.100"
```

## Fix PC1's DNS server
Set PC1's DNS server to 10.2.2.100: `netsh interface ip set dns "Ethernet0" static 10.2.2.100`. Check it yourself: `ipconfig /all` lists 10.2.2.100, and `ping www.example.com` resolves.

> On a real network the DNS server usually comes from DHCP (`dns-server`
> in the pool), so the fix is often there, not on each PC.

```hint
netsim exec PC1 'netsh interface ip set dns "Ethernet0" static 10.2.2.100'
```

```check
# why: PC1 should use 10.2.2.100 for DNS
on PC1 'ipconfig /all' | grep -q 'DNS Servers .*10.2.2.100'
```

```solution
netsim exec PC1 'netsh interface ip set dns "Ethernet0" static 10.2.2.100'
```

## A name that does not exist
On PC1, look up a name that is not there: `nslookup nope.example.com`. Check it yourself: the capture has a response that says `No such name`.

> This time the server answered at once: the name does not exist. No
> amount of network troubleshooting fixes that; the name, or its record,
> is what is wrong. Wireshark's display filter for it is
> `dns.flags.rcode == 3`.

```hint
netsim exec PC1 "nslookup nope.example.com"
```

```check
# why: the capture should hold a "No such name" answer
cap PC1 eth0 -Y dns | grep -q 'No such name'
```

```solution
netsim exec PC1 "nslookup nope.example.com"
```
