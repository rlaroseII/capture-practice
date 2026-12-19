# capture-practice

Packet capture practice, as a [cnotes](https://github.com/rlaroseII/cnotes)
course: capturing, filtering and reading the wire to find faults, with the
commands a real network takes (`sudo tcpdump -w ... &`, `kill %1`,
`tcpdump -r`, `tshark -r -Y`, and IOS-XE's `monitor capture`), on routers,
switches, PCs and a server simulated by
[netsim](https://github.com/rlaroseII/netsim). No VMs, no images, no root.

```
lab/up              # installs netsim if it is missing, starts it
cnotes course .
```

Nine lessons:

1. Your first capture: tcpdump in the background to a file, `kill %1`,
   reading it (`-nn`, `-v`, `-e`), cutting it down, copying it off.
2. Capture filters (tcpdump's: `host`, `port`, `not`, `tcp[tcpflags]`),
   display filters (Wireshark's, with `tshark -r -Y`), and Embedded Packet
   Capture on a router.
3. No address from DHCP: EPC on both sides of a router, a Discover with no
   Offer, the relay.
4. Names that do not resolve: a question nobody answers against
   `NXDomain`, where Linux really asks (resolvectl), asking a server by
   hand.
5. Replies that never come back: tcpdump at the sender, EPC near the
   receiver, the return route.
6. Refused, filtered, or silence: `Flags [R.]`, ICMP admin prohibited, and
   SYNs retried into the void.
7. VLAN tags on a trunk: a tap (where SPAN would be) sees the tags, the PC
   never does; a VLAN missing from the allowed list.
8. Two DHCP servers: a rogue's Offer in `tcpdump -v`, and DHCP snooping.
9. A routing loop: time exceeded, the same packet going round a link.

`questions/` has a quiz (`cnotes course . --quiz`): filters, what each
fault looks like, and tcpdump's options.

Each lesson loads its lab (`labs/*.lab`) and checks every step on the
capture files and devices. `$` opens the lab's shell; `netsim console PC2`
there logs in to a Linux machine, `netsim console R1` to a router. Captures
you copy off (`netsim capture save captures/x.pcap PC2:x.pcap`) go in
`captures/` (git leaves them out).

`cnotes course . --verify` runs each step's solution and checks it passes.
It needs netsim 2026-12-19 or later (tcpdump and tshark on its PCs).
