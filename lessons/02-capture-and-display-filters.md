---
title: Capture filters and display filters
section: Capturing
learn: tcpdump's capture filters (host, port, not, TCP flags) that decide what is kept, Wireshark's display filters (tshark -Y) that decide what is shown, and Embedded Packet Capture on a Cisco router
lab: basics
host: LAB
---
# Capture filters and display filters

There are two kinds of filter. They look alike, but they are different
languages:

- A **capture filter** decides what is kept at all. It is tcpdump's
  (pcap-filter), the words after tcpdump's options: `port 53`, `host
  10.2.2.100`, `not arp`. What it leaves out is gone.
- A **display filter** decides what is shown of what was kept. It is
  Wireshark's: `dns`, `ip.addr == 10.2.2.100`. `tshark -r FILE -Y`,
  Wireshark's filter bar and a Cisco capture's `display-filter` take it.

> On a busy network you filter when you capture, or the file is too big
> to read; when you do not know yet what you are looking for, you capture
> everything and filter when you read.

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
> 443)`). `host A or B` means `host A or host B`. Put a filter with
> brackets or parentheses in single quotes, so the shell leaves it alone.

## Keep only DNS
On PC2 (`netsim console PC2`): `sudo tcpdump -i eth0 -nn -w dns.pcap port 53 &`, then `dig www.example.com` and `ping -c 2 10.2.2.100`, then `kill %1`. Check it yourself: `tcpdump -nn -r dns.pcap` has the question and its answer, and no ICMP at all.

> `12345+ A? www.example.com. (33)` is the question: its ID, `+` for
> "recursion wanted", the type (`A?`, an IPv4 address) and the name.
> `12345* 2/0/0 CNAME web.example.com., A 10.2.2.100` is the answer with
> the same ID: `*` authoritative, 2 answers, 0 authority, 0 additional.
> www.example.com is an alias (CNAME) for web.example.com, whose address
> is 10.2.2.100. The pings went out; the filter never kept them.

```hint
On PC2: sudo tcpdump -i eth0 -nn -w dns.pcap port 53 &, dig www.example.com, ping -c 2 10.2.2.100, kill %1.
```

```check
# why: PC2's dns.pcap should hold DNS's answer and no ICMP (stop the capture with kill %1 first)
o=$(on PC2 'tcpdump -nn -r dns.pcap'); echo "$o" | grep -q '10.2.2.100.53 > .* 2/0/0 CNAME' && ! echo "$o" | grep -q ICMP
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w dns.pcap port 53 &" "dig www.example.com" "ping -c 2 10.2.2.100" "kill %1"
```

## Everything, filtered when you read it
Capture everything this time: `sudo tcpdump -i eth0 -nn -w all.pcap &`, then `dig www.example.com`, `ping -c 2 10.2.2.100`, `curl http://www.example.com/`, and `kill %1`. Read it three ways: `tshark -r all.pcap -Y dns`, `-Y icmp`, `-Y "tcp.port == 80"`. Check it yourself: each shows only its own kind.

> Nothing was lost, so any question can still be asked of the file:
> `-Y "ip.addr == 10.2.2.100 && !dns"`, `-Y "tcp.flags.syn == 1"`, `-Y
> "dns.flags.response == 1"`. The same filters go in Wireshark's bar.
>
> The web request is **TCP**: the three-way handshake (SYN, SYN-ACK,
> ACK), `GET / HTTP/1.1`, the `200 OK`, and a FIN from each side to
> close. tcpdump writes the flags as letters: `[S]`, `[S.]`, `[.]`,
> `[P.]`, `[F.]`, where `.` is ACK and `P` push (data).

```hint
On PC2: sudo tcpdump -i eth0 -nn -w all.pcap &, dig www.example.com, ping -c 2 10.2.2.100, curl http://www.example.com/, kill %1. Then tshark -r all.pcap -Y dns.
```

```check
# why: PC2's all.pcap should hold DNS, ICMP and HTTP
o=$(on PC2 'tshark -r all.pcap'); echo "$o" | grep -q ' DNS ' && echo "$o" | grep -q ' ICMP ' && echo "$o" | grep -q 'GET / HTTP/1.1'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w all.pcap &" "dig www.example.com" "ping -c 2 10.2.2.100" "curl http://www.example.com/" "kill %1"
```

## Only connection attempts
Keep only TCP's first segments, SYN without ACK: `sudo tcpdump -i eth0 -nn -w syns.pcap 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn' &`. Then `curl http://10.2.2.100/`, `curl http://10.2.2.100:8080/`, and `kill %1`. Check it yourself: `tcpdump -nn -r syns.pcap` has `Flags [S]` to port 80 and to 8080, and no `[S.]`.

> `tcp[tcpflags]` is the byte of TCP's flags; `& (tcp-syn|tcp-ack)` keeps
> the SYN and ACK bits; `== tcp-syn` means SYN set and ACK not. On a real
> network this shows every new connection and nothing else: who connects
> where, a scan, a host retrying a server that never answers. (`tcp[tcpflags]
> & tcp-rst != 0` keeps the resets: lesson 6.)

```hint
On PC2: sudo tcpdump -i eth0 -nn -w syns.pcap 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn' &
```

```check
# why: PC2's syns.pcap should hold SYNs to ports 80 and 8080 and nothing else
o=$(on PC2 'tcpdump -nn -r syns.pcap'); echo "$o" | grep -q '10.2.2.100.80: Flags \[S\]' && echo "$o" | grep -q '10.2.2.100.8080: Flags \[S\]' && ! echo "$o" | grep -q 'Flags \[S\.\]\|HTTP'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w syns.pcap 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn' &" "curl http://10.2.2.100/" "curl http://10.2.2.100:8080/" "kill %1"
```

## On a router: Embedded Packet Capture
Log out of PC2 and capture on R1's LAN side: `netsim console R1`, `enable`, then `monitor capture CAP interface g0/1 both`, `monitor capture CAP match any`, `monitor capture CAP start`. From the lab's shell, `netsim exec PC2 "ping -c 2 10.2.2.100"`; back on R1, `show monitor capture CAP buffer brief`. Check it yourself: `show monitor capture CAP buffer display-filter "icmp"` has the echo replies.

> **Embedded Packet Capture** (EPC) is IOS-XE's own capture (ISR 4000,
> Catalyst 8000 and 9000), in privileged EXEC, not configuration mode.
> `match any` is its capture filter; `buffer brief`, `detailed` and
> `dump` read it, and `display-filter` takes Wireshark's filters. `monitor
> capture CAP stop`, then `monitor capture CAP export flash:cap.pcap`,
> writes the file to copy off (`copy flash:cap.pcap scp:`).
>
> An older switch (a 2960) has no EPC: there the same job is a **SPAN**
> session, a copy of a port's frames sent to another port with a laptop
> running tcpdump on it (`monitor session 1 source interface Gi0/1 both`,
> `monitor session 1 destination interface Fa0/24`). netsim has no SPAN;
> its host's `netsim capture` (lesson 7) stands in for that laptop.

```hint
netsim console R1, enable, monitor capture CAP interface g0/1 both, monitor capture CAP match any, monitor capture CAP start. Then in the lab's shell: netsim exec PC2 "ping -c 2 10.2.2.100".
```

```check
# why: R1's capture point CAP should hold the echo replies
on R1 'show monitor capture CAP buffer display-filter "icmp"' | grep -q 'Echo (ping) reply'
```

```solution
netsim exec R1 "monitor capture CAP interface GigabitEthernet0/1 both" "monitor capture CAP match any" "monitor capture CAP start"
netsim exec PC2 "ping -c 2 10.2.2.100"
```
