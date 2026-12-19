---
title: No address from DHCP
section: Troubleshooting
learn: DHCP's Discover, Offer, Request and ACK on the wire, why a broadcast stops at a router, capturing on both sides of a router with Embedded Packet Capture, and the relay (ip helper-address)
lab: dhcp-relay
host: LAB
---
# No address from DHCP

PC1 gets its address from DHCP, and it has none: `ipconfig` shows no
address, and Windows says it is "unable to contact your DHCP server". The
server is R2, a network away. PC1 is someone's desk PC: you don't capture
on it, you capture where the network meets it, on its router, R1. A
capture on R1's LAN side shows which of DHCP's four messages is missing,
and one on its other side shows where it stops.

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
  PC2    192.168.1.20/24  gw 192.168.1.1
  SRV1   10.2.2.100/24  gw 10.2.2.1
```

> DHCP is four messages, **DORA**:
>
> | Message | From | To | Says |
> |---|---|---|---|
> | **D**iscover | the client, 0.0.0.0:68 | 255.255.255.255:67 | I need an address |
> | **O**ffer | a server | the client | you can have 192.168.1.100, with this mask, gateway, DNS |
> | **R**equest | the client, still broadcast | 255.255.255.255 | I take that one (and tell any other server so) |
> | **A**CK | the server | the client | yours, for this long |
>
> All four carry the same **Transaction ID**. Capture filter: `port 67 or
> port 68`; display filter: `dhcp`. A Discover with no Offer means no
> server heard it; an Offer with no ACK, the client or the server changed
> its mind; no Discover at all, the client is not asking (or the port is
> down).
>
> | On R1 (privileged EXEC) | Does |
> |---|---|
> | `monitor capture LAN interface g0/1 both` | a capture point on Gi0/1, both directions |
> | `monitor capture LAN match any` | keep everything |
> | `monitor capture LAN start` / `stop` | |
> | `show monitor capture LAN buffer display-filter "dhcp"` | read it, through a display filter |
> | `show monitor capture LAN` | its state: active or not, packets kept |

## The Discover that gets no answer
On R1 (`netsim console R1`, `enable`), capture its LAN side: `monitor capture LAN interface g0/1 both`, `monitor capture LAN match any`, `monitor capture LAN start`. From the lab's shell, `netsim exec PC1 "ipconfig /renew"`. Then on R1, `show monitor capture LAN buffer display-filter "dhcp"`. Check it yourself: PC1's Discover, to 255.255.255.255, and no Offer.

> The Discover is a broadcast. SW1 floods it to every port in the VLAN,
> so it reaches R1; a **router does not forward broadcasts** at all. R2's
> server is on the other side of R1, so it never hears the question.
> (`netsim console R1` holds this terminal; `Ctrl-]` comes back to the
> lab's shell, and the capture point keeps running on R1.)

```hint
On R1: enable, monitor capture LAN interface g0/1 both, monitor capture LAN match any, monitor capture LAN start. Then in the lab's shell: netsim exec PC1 "ipconfig /renew".
```

```check
# why: R1's LAN capture should hold PC1's Discover and no Offer
o=$(on R1 'show monitor capture LAN buffer display-filter "dhcp"'); echo "$o" | grep -q 'DHCP Discover' && ! echo "$o" | grep -q 'DHCP Offer'
```

```solution
netsim exec R1 "monitor capture LAN interface GigabitEthernet0/1 both" "monitor capture LAN match any" "monitor capture LAN start"
netsim exec PC1 "ipconfig /renew"
```

## Where it stops
Capture R1's other side too, the link toward R2: `monitor capture WAN interface g0/0 both`, `monitor capture WAN match any`, `monitor capture WAN start`. Have PC1 ask again. Check it yourself: the LAN capture has a second Discover, and `show monitor capture WAN buffer display-filter "dhcp"` has nothing: no DHCP leaves R1.

> Two captures, one on each side of a device, tell you whether the device
> passes something on. Here it does not: the question reaches R1 and
> nothing crosses to R2. Without EPC, the same two views are a capture on
> the client's switch port (SPAN) and tcpdump on the server.

```hint
On R1: monitor capture WAN interface g0/0 both, monitor capture WAN match any, monitor capture WAN start. Then netsim exec PC1 "ipconfig /renew".
```

```check
# why: R1's WAN capture should be running with no DHCP in it, while PC1 asked twice
on R1 'show monitor capture WAN' | grep -q 'Status : Active' && ! on R1 'show monitor capture WAN buffer display-filter "dhcp"' | grep -q DHCP && [ "$(on R1 'show monitor capture LAN buffer display-filter "dhcp"' | grep -c 'DHCP Discover')" -ge 2 ]
```

```solution
netsim exec R1 "monitor capture WAN interface GigabitEthernet0/0 both" "monitor capture WAN match any" "monitor capture WAN start"
netsim exec PC1 "ipconfig /renew"
```

## The relay
Make R1 relay DHCP to R2: `ip helper-address 10.0.12.2` on its LAN interface, Gi0/1. Have PC1 ask again. Check it yourself: PC1 gets 192.168.1.100, the LAN capture has all four messages, and the WAN capture has the same four between 10.0.12.1 and 10.0.12.2.

> `ip helper-address` makes R1 take a DHCP broadcast arriving on Gi0/1 and
> send it on, by unicast, to the server, with its own address on that LAN
> (192.168.1.1) in the **relay agent** field (giaddr). The server picks
> the pool from that address and answers R1, which hands the answer to
> the client. So the LAN capture shows the Offer and ACK coming from
> 192.168.1.1, and the WAN capture the relay's legs: 10.0.12.1 to
> 10.0.12.2 and back, the same Transaction ID. `show monitor capture WAN
> buffer detailed display-filter "dhcp"` has `Relay agent IP address:
> 192.168.1.1`. When you are done: `monitor capture LAN stop`, and `no
> monitor capture LAN` removes it.

```hint
On R1: configure terminal, interface g0/1, ip helper-address 10.0.12.2, end. Then netsim exec PC1 "ipconfig /renew".
```

```check
# why: PC1 should have an address from R2, through R1's relay
on R1 'show running-config interface g0/1' | grep -q 'ip helper-address 10.0.12.2' && on R1 'show monitor capture LAN buffer display-filter "dhcp"' | grep -q 'DHCP ACK' && on R1 'show monitor capture WAN buffer display-filter "dhcp"' | grep -q '10.0.12.2 → 10.0.12.1 .*DHCP ACK'
```

```solution
netsim exec R1 "configure terminal" "interface GigabitEthernet0/1" "ip helper-address 10.0.12.2" "end"
netsim exec PC1 "ipconfig /renew"
```
