---
title: Two DHCP servers
section: Troubleshooting
learn: spotting a second (rogue) DHCP server from its Offer, which Offer a client takes, and DHCP snooping
lab: rogue
host: LAB
---
# Two DHCP servers

Users on SW1 get addresses in 172.16.66.0/24 and cannot reach anything.
The LAN is 192.168.1.0/24, served by R1. Someone has plugged in a device
that serves DHCP too. A capture of one Discover shows every server that
answers it.

```
    +----+                    +-------+
    | R1 |                    | ROGUE |
    +----+                    +-------+
       |Gi0/1                     |Gi0/1
       |                          |
       |                          |
       |                          |
       |                          |
       |  Gi0/1 +-----+ Fa0/5     |
       +--------| SW1 |-----------+
                +-----+
                   |
                   |
       +-----------+-----------+
       |Fa0/1                  |Fa0/2
       |                       |
    +-----+                 +-----+
    | PC1 |                 | PC2 |
    +-----+                 +-----+


  R1    Gi0/1 192.168.1.1/24
  ROGUE Gi0/1 172.16.66.1/24
  PC1    172.16.66.2/24  gw 172.16.66.1
  PC2    172.16.66.3/24  gw 172.16.66.1
```

> Every DHCP server that hears a Discover sends an Offer, and the client
> takes the **first** to arrive: it names that server (its Server
> Identifier) in its Request, which is broadcast so the others know they
> were not chosen. Two Offers for one Transaction ID mean two servers;
> the Offer's source IP and MAC say where the second one is. Display
> filter for Offers: `dhcp.option.dhcp == 2`; here, `dhcp`.

## Two answers to one question
Capture DHCP on PC1's port and have PC1 ask again (`ipconfig /renew`). Check it yourself: one Discover, two Offers (from 172.16.66.1 and from 192.168.1.1), and PC1 takes the first.

> `netsim capture show -V` on the Offers shows each one's source MAC:
> `show mac address-table address MAC` on SW1 then gives the port the
> rogue is on (Fa0/5).

```hint
netsim capture start PC1 eth0 -f "port 67 or port 68", then netsim exec PC1 "ipconfig /renew".
```

```check
# why: the capture should hold Offers from two servers
o=$(cap PC1 eth0 -Y dhcp); echo "$o" | grep -q '172.16.66.1 → .*DHCP Offer' && echo "$o" | grep -q '192.168.1.1 → .*DHCP Offer'
```

```solution
netsim capture start PC1 eth0 -f "port 67 or port 68"
netsim exec PC1 "ipconfig /renew"
```

## Only the real server
Turn on DHCP snooping on SW1 for VLAN 1, trust only Gi0/1 (the port toward R1), and have PC1 ask again. Check it yourself: one Offer, from 192.168.1.1, and PC1 has an address in 192.168.1.0/24.

> **DHCP snooping** drops server messages (Offer, ACK) arriving on
> untrusted ports, so only the trusted uplink can answer. `ip dhcp
> snooping`, `ip dhcp snooping vlan 1`, and `ip dhcp snooping trust` on
> Gi0/1. Here R1 is the server itself, not a relay, so also `no ip dhcp
> snooping information option` (or R1 refuses the option 82 the switch
> would add).

```hint
On SW1: configure terminal, ip dhcp snooping, ip dhcp snooping vlan 1, no ip dhcp snooping information option, interface g0/1, ip dhcp snooping trust, end.
```

```check
# why: PC1 should get its address from R1 only
on PC1 'ipconfig' | grep -q 'IPv4 Address.*192\.168\.1\.' && cap PC1 eth0 -Y dhcp | awk '/DHCP Discover/ { n = 0; d = 1 } /DHCP Offer/ { n++ } END { exit !(d && n == 1) }'
```

```solution
netsim exec SW1 "configure terminal" "ip dhcp snooping" "ip dhcp snooping vlan 1" "no ip dhcp snooping information option" "interface GigabitEthernet0/1" "ip dhcp snooping trust" "end"
netsim exec PC1 "ipconfig /renew"
```
