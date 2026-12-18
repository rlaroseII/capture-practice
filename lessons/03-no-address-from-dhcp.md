---
title: No address from DHCP
section: Troubleshooting
learn: DHCP's Discover, Offer, Request and ACK on the wire, why a broadcast stops at a router, finding where it stops with a second capture, and the relay (ip helper-address)
lab: dhcp-relay
host: LAB
---
# No address from DHCP

PC1 gets its address from DHCP, and it has none: `ipconfig` shows no
address, and Windows says it is "unable to contact your DHCP server". The
server is R2, a network away. A capture shows which of DHCP's four
messages is missing, and a second capture shows where it stops.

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

## The Discover that gets no answer
Capture DHCP on PC1's port, then have PC1 ask again (`netsim exec PC1 "ipconfig /renew"`). Check it yourself: the capture has PC1's Discover, to 255.255.255.255, and no Offer.

> The Discover is a broadcast. A switch floods a broadcast to every port
> in the VLAN; a **router does not forward broadcasts** at all. R2's
> server is on the other side of R1, so it never hears the question.

```hint
netsim capture start PC1 eth0 -f "port 67 or port 68", then netsim exec PC1 "ipconfig /renew".
```

```check
# why: the capture should hold PC1's Discover and no Offer
o=$(cap PC1 eth0 -Y dhcp); echo "$o" | grep -q 'DHCP Discover' && ! echo "$o" | grep -q 'DHCP Offer'
```

```solution
netsim capture start PC1 eth0 -f "port 67 or port 68"
netsim exec PC1 "ipconfig /renew"
```

## Where it stops
Capture on R1's Gi0/0, the link toward R2, keeping DHCP's server port (67), and have PC1 ask again. Check it yourself: PC1's capture has a second Discover, and `netsim capture show R1 Gi0/0` has nothing: no DHCP leaves R1.

> Two captures, one on each side of a device, tell you whether the
> device passes something on. Here it does not: the question reaches R1
> (PC1's capture shows it leave) and nothing crosses to R2. On a real
> network that is a capture on the client and one on the router's or
> server's side (a SPAN port, or tcpdump on the server).

```hint
netsim capture start R1 Gi0/0 -f "port 67", then netsim exec PC1 "ipconfig /renew".
```

```check
# why: R1 Gi0/0 should be captured, with no DHCP, while PC1 asked twice
caps | grep -q '^R1 Gi0/0 ' && ! cap R1 Gi0/0 | grep -q DHCP && [ "$(cap PC1 eth0 -Y dhcp | grep -c 'DHCP Discover')" -ge 2 ]
```

```solution
netsim capture start R1 Gi0/0 -f "port 67"
netsim exec PC1 "ipconfig /renew"
```

## The relay
Make R1 relay DHCP to R2 (`ip helper-address 10.0.12.2` on the LAN interface, Gi0/1), and have PC1 ask again. Check it yourself: PC1 gets 192.168.1.100, its capture has all four messages, and R1 Gi0/0's capture has the same four between 10.0.12.1 and 10.0.12.2.

> `ip helper-address` makes R1 take a DHCP broadcast arriving on Gi0/1 and
> send it on, by unicast, to the server, with its own address on that LAN
> (192.168.1.1) in the **relay agent** field (giaddr). The server picks
> the pool from that address and answers R1, which hands the answer to
> the client. So PC1's capture shows the Offer and ACK coming from
> 192.168.1.1, and R1 Gi0/0's shows the relay's legs: 10.0.12.1 to
> 10.0.12.2 and back, the same Transaction ID. `show monitor capture`'s
> `-V` view (`netsim capture show R1 Gi0/0 -V`) has `Relay agent IP
> address: 192.168.1.1`.

```hint
netsim console R1, then: configure terminal, interface g0/1, ip helper-address 10.0.12.2, end. Then netsim exec PC1 "ipconfig /renew".
```

```check
# why: PC1 should have an address from R2, through R1's relay
on R1 'show running-config interface g0/1' | grep -q 'ip helper-address 10.0.12.2' && cap PC1 eth0 -Y dhcp | grep -q 'DHCP ACK' && cap R1 Gi0/0 | grep -q '10.0.12.2 → 10.0.12.1 .*DHCP ACK'
```

```solution
netsim exec R1 "configure terminal" "interface GigabitEthernet0/1" "ip helper-address 10.0.12.2" "end"
netsim exec PC1 "ipconfig /renew"
```
