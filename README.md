# capture-practice

Packet capture practice, as a [cnotes](https://github.com/rlaroseII/cnotes)
course: capturing, filtering and reading the wire to find faults, on routers,
switches, PCs and a server simulated by
[netsim](https://github.com/rlaroseII/netsim). No VMs, no images, no root.

```
lab/up              # installs netsim if it is missing, starts it
cnotes course .
```

Nine lessons:

1. Your first capture: a capture on a port, ARP and a ping, TTL, the
   timers' frames, saving a `.pcap`.
2. Capture filters (tcpdump's: `host`, `port`, `not`, `tcp[tcpflags]`) and
   display filters (Wireshark's: `dns`, `ip.addr ==`).
3. No address from DHCP: a Discover with no Offer, a second capture to see
   where it stops, the relay.
4. Names that do not resolve: a question nobody answers against "no such
   name", asking a server by hand.
5. Replies that never come back: a capture at each end, the return route.
6. Refused, filtered, or silence: a reset, ICMP administratively
   prohibited, and SYNs retried into the void.
7. VLAN tags on a trunk: 802.1Q tags, a VLAN missing from the allowed list.
8. Two DHCP servers: a rogue's Offer, and DHCP snooping.
9. A routing loop: time exceeded, the same packet going round.

`questions/` has a quiz (`cnotes course . --quiz`): filters, what each
fault looks like, and tcpdump's options.

Each lesson loads its lab (`labs/*.lab`) and checks every step on the
captures and devices. `$` opens the lab's shell, where `netsim capture`
runs. Captures you save go in `captures/` (git leaves them out).

`cnotes course . --verify` runs each step's solution and checks it passes.
It needs netsim 2026-12-18 or later (capture filters, `no ip
unreachables`, every DHCP server offering).
