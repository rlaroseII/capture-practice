---
title: Two DHCP servers
section: Troubleshooting
learn: spotting a second (rogue) DHCP server from its Offer in tcpdump -v, which Offer a client takes, finding the rogue's port, and DHCP snooping
lab: rogue
host: LAB
---
# Two DHCP servers

Users on SW1 get addresses in 172.16.66.0/24 and cannot reach anything.
The LAN is 192.168.1.0/24, served by R1. Someone has plugged in a device
that serves DHCP too. A capture of one Discover, on a client, shows every
server that answers it.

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
> Identifier, option 54) in its Request, which is broadcast so the others
> know they were not chosen. Two Offers for one Discover mean two servers;
> the Offer's source IP and MAC say where the second one is.
>
> `tcpdump -v` prints DHCP's fields under each packet: `Your-IP` (the
> address offered), `DHCP-Message (53)` (Discover, Offer, Request, ACK),
> `Server-ID (54)`, `Default-Gateway (3)`. In Wireshark: display filter
> `dhcp.option.dhcp == 2` for the Offers.

## Two answers to one question
On PC2 (`netsim console PC2`): `sudo tcpdump -i eth0 -nn -v -w dhcp.pcap port 67 or port 68 &`, then ask for an address, `sudo dhclient -v eth0`, then `kill %1`. Check it yourself: `tcpdump -nn -v -r dhcp.pcap` has one Discover and two Offers, from 172.16.66.1 and from 192.168.1.1, and PC2's Request names the first.

> dhclient's own lines say only `DHCPOFFER of 172.16.66.3 from
> 172.16.66.1`: the client reports the Offer it took, never the other.
> Only the capture shows both. `tcpdump -nn -e -r dhcp.pcap` shows each
> Offer's source MAC; `show mac address-table address MAC` on SW1 (the
> MAC written as `xxxx.xxxx.xxxx`) gives the port the rogue is on: Fa0/5.

```hint
On PC2: sudo tcpdump -i eth0 -nn -v -w dhcp.pcap port 67 or port 68 &, sudo dhclient -v eth0, kill %1.
```

```check
# why: PC2's dhcp.pcap should hold Offers from two servers (stop the capture with kill %1 first)
o=$(on PC2 'tcpdump -nn -r dhcp.pcap'); echo "$o" | grep -q '172.16.66.1.67 > .*BOOTP/DHCP, Reply' && echo "$o" | grep -q '192.168.1.1.67 > .*BOOTP/DHCP, Reply'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -v -w dhcp.pcap port 67 or port 68 &" "sudo dhclient -v eth0" "kill %1"
```

## Only the real server
Turn on DHCP snooping on SW1 for VLAN 1, trusting only Gi0/1 (the port toward R1). Then on PC2 give the rogue's address back (`sudo dhclient -r eth0`), capture into `dhcp2.pcap` and ask again. Check it yourself: one Offer, from 192.168.1.1, and `ip -br addr` shows PC2 in 192.168.1.0/24.

> **DHCP snooping** drops server messages (Offer, ACK) arriving on
> untrusted ports, so only the trusted uplink can answer. `ip dhcp
> snooping`, `ip dhcp snooping vlan 1`, and `ip dhcp snooping trust` on
> Gi0/1. Here R1 is the server itself, not a relay, so also `no ip dhcp
> snooping information option` (or R1 refuses the option 82 the switch
> would add). SW1 logs each Offer it drops: `show logging`.

```hint
On SW1: enable, configure terminal, ip dhcp snooping, ip dhcp snooping vlan 1, no ip dhcp snooping information option, interface g0/1, ip dhcp snooping trust, end. Then on PC2: sudo dhclient -r eth0, sudo tcpdump -i eth0 -nn -v -w dhcp2.pcap port 67 or port 68 &, sudo dhclient -v eth0, kill %1.
```

```check
# why: PC2 should get its address from R1 only
on PC2 'ip -br addr' | grep -q 'eth0 .*192\.168\.1\.' && o=$(on PC2 'tcpdump -nn -r dhcp2.pcap') && echo "$o" | grep -q '192.168.1.1.67 > .*BOOTP/DHCP, Reply' && ! echo "$o" | grep -q '172.16.66.1.67 >'
```

```solution
netsim exec SW1 "configure terminal" "ip dhcp snooping" "ip dhcp snooping vlan 1" "no ip dhcp snooping information option" "interface GigabitEthernet0/1" "ip dhcp snooping trust" "end"
netsim exec PC2 "sudo dhclient -r eth0" "sudo tcpdump -i eth0 -nn -v -w dhcp2.pcap port 67 or port 68 &" "sudo dhclient -v eth0" "kill %1"
```
