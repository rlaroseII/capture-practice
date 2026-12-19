---
exam: Reading the wire
count: 19
minutes: 24
pass: 75
---
Capture and display filters, tcpdump's options and its workflow, Embedded Packet Capture, and what each fault looks like in a capture.

## Which filter decides what a capture keeps at all?
- [x] A capture filter, such as tcpdump's `port 53`
- [ ] A display filter, such as Wireshark's `dns`
- [ ] Either: they are the same language
- [ ] Neither: a capture always keeps everything

> A capture filter (pcap-filter) drops what it does not match before it
> is stored. A display filter only hides from view what was kept.

## Which is a display filter, not a capture filter?
- [ ] `host 10.2.2.100 and port 443`
- [x] `ip.addr == 10.2.2.100 && tcp.port == 443`
- [ ] `tcp[tcpflags] & tcp-rst != 0`
- [ ] `net 192.168.1.0/24`

> Wireshark's display filters name fields (`ip.addr`, `tcp.port`) and use
> `==`, `&&`, `||`. tcpdump's capture filters use `host`, `port`, `net`,
> `and`, `or`.

## What does tcpdump's `host 10.0.0.5 or 10.0.0.6` keep?
- [x] Packets to or from either address
- [ ] Packets to or from 10.0.0.5, and anything on port 10.0.0.6
- [ ] Nothing: tcpdump refuses it
- [ ] Packets between the two addresses only

> After `or`, a bare address repeats the last qualifier: it reads as
> `host 10.0.0.5 or host 10.0.0.6`.

## In a tcpdump filter, how do `and` and `or` combine?
- [ ] `and` binds tighter than `or`, as in most languages
- [x] They have the same precedence and run left to right: use parentheses
- [ ] `or` binds tighter than `and`
- [ ] They cannot be mixed in one filter

> `host A and port 80 or port 443` is `(host A and port 80) or port 443`.
> Write `host A and (port 80 or port 443)`.

## What does `tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn` keep?
- [x] The first segment of each new connection: SYN set, ACK not
- [ ] Every segment with SYN or ACK set
- [ ] SYN-ACKs only
- [ ] Every TCP segment

> The mask keeps the SYN and ACK bits; equal to SYN alone means a client
> opening a connection.

## Which tcpdump options write a capture to a file you can open in Wireshark?
- [x] `-w capture.pcap`
- [ ] `-r capture.pcap`
- [ ] `-nn`
- [ ] `-c capture.pcap`

> `-w` writes, `-r` reads one back, `-nn` shows numbers instead of names,
> `-c N` stops after N packets.

## A client's capture shows its DHCP Discover and no Offer. What is most likely?
- [x] No server heard the broadcast: the server is beyond a router and no relay forwards it
- [ ] The server offered an address the client refused
- [ ] The client already has an address
- [ ] The DHCP server's pool is in a different VLAN than the server

> Routers do not forward broadcasts; `ip helper-address` relays DHCP to a
> server on another network.

## One Discover is answered by two Offers from different addresses. What does it mean?
- [x] Two DHCP servers on the segment, one of them probably rogue
- [ ] The client asked twice
- [ ] The relay duplicated the Offer
- [ ] Normal: every server sends two Offers

> The client takes the first Offer. DHCP snooping, with only the uplink
> trusted, drops Offers from anywhere else.

## A capture shows DNS queries repeated, none answered. What does that rule out?
- [x] That the name does not exist: no server answered at all
- [ ] That the client uses the wrong DNS server
- [ ] That the path to the server is blocked
- [ ] That the server is down

> "No such name" is an answer (NXDOMAIN). Unanswered queries point at the
> server, its address in the client's settings, or the path to it.

## A ping times out. A capture on the target shows the requests arriving and its replies leaving. Where is the fault?
- [ ] On the way to the target
- [x] On the way back: a device between the target and the sender cannot route the replies
- [ ] In the target's firewall
- [ ] In the sender's ARP cache

> Routing is decided separately in each direction; a missing return route
> is the classic one-way failure.

## What does a TCP RST answering your SYN mean?
- [x] The host is reachable and nothing listens on that port
- [ ] A firewall on the way blocked the connection
- [ ] The host is down
- [ ] The connection worked and closed

> A closed port answers with a reset from the host itself; a filter
> answers with ICMP (or not at all).

## Your SYN is answered by ICMP type 3, code 13, from a router. What blocked it?
- [ ] The server's application
- [x] An access list or firewall on that router
- [ ] A missing route on that router
- [ ] The router's ARP table

> Code 13 is "communication administratively prohibited". A missing route
> sends code 0 or 1 (net or host unreachable).

## A capture shows the same SYN sent again after 1, 2, 4 and 8 seconds, and nothing back. What is it?
- [x] Something drops the SYN without answering: a firewall, or the path
- [ ] The server refused the connection
- [ ] The client's TCP is broken
- [ ] The server is answering too slowly

> TCP retries with a doubling wait when nothing comes back. A device with
> `no ip unreachables` or a firewall that drops silently looks like this.

## Where must you capture to see a frame's 802.1Q VLAN tag?
- [ ] On the PC's own network card
- [x] On the trunk between the switch and the router (or another switch)
- [ ] On any access port in that VLAN
- [ ] On the router's loopback

> Access ports carry untagged frames; only a trunk carries tags (except
> for its native VLAN).

## A PC's ARP for its gateway goes unanswered, and the trunk to the router carries no frame of the PC's VLAN. What is the likely fault?
- [x] The trunk's allowed VLAN list does not include that VLAN
- [ ] The router's subinterface has the wrong address
- [ ] The PC has the wrong default gateway
- [ ] The router's ACL blocks ARP

> If the VLAN's frames never reach the trunk, the switch is not sending
> them there: `switchport trunk allowed vlan add N`.

## A ping returns "Time to live exceeded" and a capture on a link shows the same echo request crossing again and again with a falling TTL. What is it?
- [x] A routing loop: two routers sending the destination to each other
- [ ] A switching loop: spanning tree is off
- [ ] The destination is too far away for the default TTL
- [ ] An access list dropping the echo

> Each crossing costs one TTL; at zero the router sends ICMP time
> exceeded (type 11). Traceroute shows the two routers taking turns.

## You start `sudo tcpdump -i eth0 -w web.pcap port 80 &` and run curl. `tcpdump -r web.pcap` shows nothing. What is the likely reason?
- [x] tcpdump is still running and has not written its buffer yet: stop it (`kill %1`) first
- [ ] `-w` writes only summaries, so `-r` cannot read them
- [ ] Reading a capture file needs `sudo`
- [ ] A capture filter cannot be used with `-w`

> tcpdump writes to a file in blocks. Until it stops (or a block fills),
> the file can hold only its header. `kill %1` ends the job and flushes
> it; reading a file needs no root.

## What does `-nn` do in `tcpdump -nn`?
- [x] Prints addresses and ports as numbers, looking up neither host names nor service names
- [ ] Captures from no network card, only from a file
- [ ] Keeps no packets, only counts them
- [ ] Turns off promiscuous mode

> `-n` stops host name lookups; `-nn` stops port names too (`53`, not
> `domain`). It is faster, and the lookups make DNS traffic of their own.

## On an IOS-XE router, which commands capture what crosses Gi0/1?
- [x] `monitor capture CAP interface g0/1 both`, `monitor capture CAP match any`, `monitor capture CAP start`
- [ ] `debug ip packet detail` on Gi0/1
- [ ] `monitor session 1 source interface g0/1`, then `show monitor session 1 buffer`
- [ ] `ip traffic-export apply CAP` on Gi0/1, then `show capture`

> Embedded Packet Capture: a capture point on the interface, a match (its
> capture filter), start; `show monitor capture CAP buffer brief` reads it
> and `monitor capture CAP export flash:cap.pcap` saves it. A `monitor
> session` is SPAN: it copies frames to another port and keeps nothing
> itself.
