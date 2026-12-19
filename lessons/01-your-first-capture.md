---
title: Your first capture
section: Capturing
learn: what a packet capture is, starting one on a port, ARP and a ping on the wire, TTL, the timers' frames, and saving a .pcap for Wireshark
lab: basics
host: LAB
---
# Your first capture

A **packet capture** records every frame that crosses a port: what the
devices really sent, not what their settings say they should. On a real
network you capture with **tcpdump** (on a Linux host or a firewall), with
**Wireshark** on a PC, or with a switch's mirror (SPAN) port. In this lab
`netsim capture` does the same on any port of any device, and shows what
it kept the way Wireshark's text version, **tshark**, prints it.

```setup
rm -f captures/first.pcap
```

`$` opens the lab's shell beside this note: the lessons' captures start
there. `netsim exec PC1 "ping 10.2.2.100"` runs a command on a device
without leaving it; `netsim console PC1` gives you its prompt (`Ctrl-]`
comes back).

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

> | Command | Does |
> |---|---|
> | `netsim capture start PC1 eth0` | capture on PC1's port, both ways (`in` or `out`: one) |
> | `netsim capture show` | a line a frame: number, time, source, destination, protocol, length, what it is |
> | `netsim capture show -V -c 3` | every field of the first 3 frames, as Wireshark shows them |
> | `netsim capture show -x` | the bytes, in hex |
> | `netsim capture save captures/x.pcap` | a file Wireshark, tshark and termshark open |
> | `netsim capture list`, `stop`, `clear` | the captures, stop them, forget them |
>
> With more than one capture running, `show` and `save` take the device
> and port: `netsim capture show SRV1 eth0`.

## Start a capture on PC1's port
Press `$` in cnotes to open the lab's shell beside the notes (the pane that says "The lab's shell"), and type there: `netsim capture start PC1 eth0`. Check it yourself: `netsim capture list` shows `PC1 eth0` running.

> A capture on a PC's port sees what the PC sends and what is sent to it,
> plus broadcasts and multicasts from its neighbours. On a switch port
> facing the PC it would see the same frames; on a trunk, the frames of
> every VLAN, tagged.

```hint
netsim capture start PC1 eth0
```

```check
# why: no capture is running on PC1 eth0
caps | grep -q '^PC1 eth0 .*running'
```

```solution
netsim capture start PC1 eth0
```

## A ping, frame by frame
Have PC1 ping SRV1 (`netsim exec PC1 "ping 10.2.2.100"`), then read the capture. Check it yourself: `netsim capture show` has PC1's ARP for its gateway, then echo requests from 192.168.1.10 to 10.2.2.100 and replies back, with `ttl=128` going out and `ttl=62` coming back.

> First **ARP**: SRV1 is on another network, so PC1 sends the ping to its
> gateway, and needs the gateway's MAC address: `Who has 192.168.1.1? Tell
> 192.168.1.10`, broadcast, and R1's answer, `192.168.1.1 is at ...`. Then
> the **echo request** and **echo reply**, paired by their id and sequence
> number (`request in 3`). The first ping often gets no reply: R1 and R2
> have to ARP for the next hop too, and a router drops the packet that was
> waiting.
>
> The **TTL** says how far a packet has come. Windows starts at 128, Linux
> at 64, IOS at 255, and each router takes one: SRV1 (Linux) answers with
> 64, R2 and R1 each take one, so the reply reaches PC1 with 62. A TTL
> tells you who answered and how many routers are in the way.
>
> Between them are frames nobody asked for: **STP** (spanning tree, every
> 2 seconds from SW1) and **CDP** (every 60). A capture always has some
> background; the next lesson filters it out. `netsim capture show -V -c
> 4` shows the fields of the first four frames: Ethernet's addresses, IP's
> TTL and protocol, ICMP's type.

```hint
netsim exec PC1 "ping 10.2.2.100", then netsim capture show.
```

```check
# why: the capture has no echo reply from SRV1
cap PC1 eth0 -Y "icmp.type==0" | grep -q 'Echo (ping) reply'
```

```solution
netsim exec PC1 "ping 10.2.2.100"
```

## Save it for Wireshark
Save the capture as `captures/first.pcap`, in this course's folder. Check it yourself: `ls -l captures/` lists it.

> A `.pcap` is the file every capture tool reads and writes: `tcpdump -w`
> writes one, Wireshark opens it, and so do `tshark -r` and `termshark -r`
> in a terminal. In cnotes, `:attach captures/first.pcap` (from a cnotes
> started in this folder) puts it with the lesson's note, and `V` on its
> line opens it.
>
> On your own computer the same thing is `:capture` in cnotes: tcpdump on
> your real network card, the `.pcap` kept with the note you are on.

```hint
netsim capture save captures/first.pcap
```

```check local
# why: there is no capture in captures/first.pcap
test -s captures/first.pcap && [ "$(od -An -tx1 -N4 captures/first.pcap | tr -d ' ')" = d4c3b2a1 ]
```

```solution
netsim capture save captures/first.pcap PC1 eth0
```
