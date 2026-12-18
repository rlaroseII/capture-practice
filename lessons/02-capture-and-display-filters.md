---
title: Capture filters and display filters
section: Capturing
learn: tcpdump's capture filters (host, port, net, and/or/not, TCP flags) that decide what is kept, and Wireshark's display filters that decide what is shown
lab: basics
host: LAB
---
# Capture filters and display filters

There are two kinds of filter, and they look alike but are different
languages:

- A **capture filter** decides what is kept at all. It is tcpdump's
  (pcap-filter): `port 53`, `host 10.2.2.100`, `not arp`. What it leaves
  out is gone. `netsim capture start ... -f "port 53"`, `tcpdump -i eth0
  port 53`, cnotes's `:capture --filter "port 53"`, and Wireshark's
  "Capture filter" box all take it.
- A **display filter** decides what is shown from what was kept. It is
  Wireshark's: `dns`, `ip.addr == 10.2.2.100`, `tcp.port == 443`. `netsim
  capture show -Y dns`, `tshark -r x.pcap -Y dns`, and Wireshark's filter
  bar take it.

> On a busy network you filter at capture time, or the file is too big to
> read; when you do not know yet what you are looking for, you capture
> everything and filter the display.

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

> | Capture filter (tcpdump) | Display filter (Wireshark) | Keeps |
> |---|---|---|
> | `host 10.2.2.100` | `ip.addr == 10.2.2.100` | to or from that address |
> | `src host 10.2.2.100` | `ip.src == 10.2.2.100` | from it |
> | `port 53` | `udp.port == 53 \|\| tcp.port == 53` (or `dns`) | DNS |
> | `tcp port 443` | `tcp.port == 443` | HTTPS |
> | `net 192.168.1.0/24` | `ip.addr == 192.168.1.0/24` | a network |
> | `icmp` | `icmp` | pings and ICMP's errors |
> | `not arp and not stp` | `!arp && !stp` | less background |
> | `tcp[tcpflags] & tcp-rst != 0` | `tcp.flags.reset == 1` | resets |
>
> In a capture filter, `and` and `or` have the same precedence and run
> left to right: use parentheses (`host 10.2.2.100 and (port 80 or port
> 443)`). `host A or B` means `host A or host B`.

## Keep only DNS
Start a capture on PC2's eth0 that keeps only DNS (port 53). Then on PC2 run `dig www.example.com` and `ping -c 2 10.2.2.100`. Check it yourself: `netsim capture show` has the DNS question and its answer, and no ICMP at all.

> PC2 is Linux: `netsim exec PC2 "dig www.example.com"`. The answer has
> two records: www.example.com is an alias (CNAME) for web.example.com,
> whose address (A) is 10.2.2.100. The pings went out, but the filter
> never kept them.

```hint
netsim capture start PC2 eth0 -f "port 53", then netsim exec PC2 "dig www.example.com" "ping -c 2 10.2.2.100".
```

```check
# why: PC2's capture should hold DNS's answer and no ICMP
o=$(cap PC2 eth0); echo "$o" | grep -q 'Standard query response' && ! echo "$o" | grep -q ICMP
```

```solution
netsim capture start PC2 eth0 -f "port 53"
netsim exec PC2 "dig www.example.com" "ping -c 2 10.2.2.100"
```

## One server, without DNS
Start PC2's capture again, keeping what goes to or from 10.2.2.100 except DNS. On PC2, `curl http://www.example.com/`. Check it yourself: the capture has the TCP handshake and the HTTP request and response, and no DNS (curl looked the name up, but the filter left it out).

> Starting a capture on a port that has one replaces it. `host 10.2.2.100
> and not port 53` keeps both directions of everything with SRV1. The
> web request is **TCP**: the three-way handshake (SYN, SYN-ACK, ACK),
> `GET / HTTP/1.1`, the `200 OK`, and FIN from both sides to close.

```hint
netsim capture start PC2 eth0 -f "host 10.2.2.100 and not port 53", then netsim exec PC2 "curl http://www.example.com/".
```

```check
# why: the capture should hold HTTP with SRV1 and no DNS
o=$(cap PC2 eth0); echo "$o" | grep -q 'GET / HTTP' && ! echo "$o" | grep -q DNS
```

```solution
netsim capture start PC2 eth0 -f "host 10.2.2.100 and not port 53"
netsim exec PC2 "curl http://www.example.com/"
```

## Everything, filtered when you read it
Capture everything on PC2 (no `-f`), and on PC2 run `dig www.example.com`, `ping -c 2 10.2.2.100` and `curl http://www.example.com/`. Then read it three ways: `netsim capture show -Y dns`, `-Y icmp`, `-Y "tcp.port==80"`. Check it yourself: each shows only its own kind.

> Nothing was lost this time, so any question can still be asked of the
> capture afterwards: `-Y "ip.addr==10.2.2.100 && !dns"`, `-Y
> "tcp.flags.syn==1"`, `-Y arp`. The same filters go in Wireshark's bar,
> and after `tshark -r FILE -Y`.

```hint
netsim capture start PC2 eth0, then netsim exec PC2 "dig www.example.com" "ping -c 2 10.2.2.100" "curl http://www.example.com/".
```

```check
# why: PC2's capture should be unfiltered and hold DNS, ICMP and HTTP
caps | grep '^PC2 eth0 ' | grep -qv 'filter:' && o=$(cap PC2 eth0) && echo "$o" | grep -q DNS && echo "$o" | grep -q ICMP && echo "$o" | grep -q HTTP
```

```solution
netsim capture start PC2 eth0
netsim exec PC2 "dig www.example.com" "ping -c 2 10.2.2.100" "curl http://www.example.com/"
```

## Only connection attempts
Keep only TCP's first segments, SYNs without ACK: `-f "tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn"`. On PC2, `curl http://10.2.2.100/` and `curl http://10.2.2.100:8080/`. Check it yourself: two `[SYN]` lines, one to port 80 and one to 8080, and no SYN-ACK, no HTTP.

> `tcp[tcpflags]` is the byte of TCP's flags; `& (tcp-syn|tcp-ack)` keeps
> the SYN and ACK bits; `== tcp-syn` means SYN set and ACK not. On a real
> network this shows every new connection and nothing else: who is
> connecting where, a scan, a host retrying a server that never answers.
> (`tcp[tcpflags] & tcp-rst != 0` keeps the resets: lesson 6.)

```hint
netsim capture start PC2 eth0 -f "tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn"
```

```check
# why: the capture should hold SYNs to ports 80 and 8080 and nothing else
o=$(cap PC2 eth0); echo "$o" | grep -q '→ 80 \[SYN\]' && echo "$o" | grep -q '→ 8080 \[SYN\]' && ! echo "$o" | grep -q 'SYN, ACK\|HTTP'
```

```solution
netsim capture start PC2 eth0 -f "tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn"
netsim exec PC2 "curl http://10.2.2.100/" "curl http://10.2.2.100:8080/"
```
