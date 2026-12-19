---
title: Your first capture
section: Capturing
learn: tcpdump as on a server - a capture to a file in the background, stopping it, reading it (-nn, -v, -e), cutting it down with a filter, and copying the .pcap off for Wireshark
lab: basics
host: LAB
---
# Your first capture

A **packet capture** records every frame that crosses an interface: what
the machines really sent, not what their settings say they should. On a
Linux server you capture with **tcpdump**, on a Cisco router or switch with
**Embedded Packet Capture**, and you read the file with tcpdump, **tshark**
or Wireshark. This lab's devices are netsim's, and they take those same
commands.

```setup
rm -f captures/first.pcap
```

`$` opens the lab's shell beside this note. There, `netsim console PC2`
logs you in to PC2, a Linux machine, as ssh would; `Ctrl-]` logs out and
comes back to the lab's shell.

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

> | On PC2 | Does |
> |---|---|
> | `sudo tcpdump -i eth0 -nn -w first.pcap &` | capture eth0 into a file, in the background (`[1] 2417`) |
> | `jobs`, `kill %1` | see it running; stop it (it says how many packets it kept) |
> | `tcpdump -nn -r first.pcap` | read the file, a line a packet (reading needs no root) |
> | `tcpdump -nn -v -r first.pcap`, `-e` | each packet's IP header (its TTL); its MAC addresses |
> | `tshark -r first.pcap`, `-V` | the same file as Wireshark lists it; every field |
> | `sudo tcpdump -i eth0 -nn icmp &` | no `-w`: the lines come on the screen as packets arrive |
>
> Capturing needs root (`sudo`): a capture sees traffic that is not
> yours. `-nn` prints addresses and ports as numbers instead of looking
> names up (which is slow, and makes DNS traffic of its own). `-w` keeps
> every packet whole, in a `.pcap`; without it you get one-line summaries
> that scroll away.
>
> netsim's one difference: a capture in the foreground holds the
> terminal, so netsim gives it ten seconds of lab time (or until `-c N`
> packets) and stops it as `Ctrl-C` would. Run it with `&` to make
> traffic while it listens.

## Capture a ping into a file
In the lab's shell, `netsim console PC2`. On PC2, start a capture in the background: `sudo tcpdump -i eth0 -nn -w first.pcap &`. Then `ping -c 3 10.2.2.100`, and stop the capture: `kill %1`. Check it yourself: `tcpdump -nn -r first.pcap` lists PC2's echo requests and SRV1's replies.

> `&` runs tcpdump as a **job** of your shell: the prompt comes back, so
> you can make the traffic you want to see. `kill %1` stops job 1;
> tcpdump prints `N packets captured`, and bash `[1]+  Done`. Stop it
> before you read the file: tcpdump writes in blocks, and until it stops
> the file can be empty. Logging out (`Ctrl-]`) stops it too, as closing
> an ssh session would.
>
> The first ping or two often get no reply: R1 and R2 each have to ARP
> for the next hop, and a Cisco router drops the packet that was waiting.
> The capture shows the request leave and nothing come back.

```hint
netsim console PC2, then on PC2: sudo tcpdump -i eth0 -nn -w first.pcap &, then ping -c 3 10.2.2.100, then kill %1.
```

```check
# why: PC2 has no first.pcap with SRV1's echo reply in it (stop the capture with kill %1 before reading it)
on PC2 'tcpdump -nn -r first.pcap icmp' | grep -q 'ICMP echo reply'
```

```solution
netsim exec PC2 "sudo tcpdump -i eth0 -nn -w first.pcap &" "ping -c 3 10.2.2.100" "kill %1"
```

## Read it, then keep only the replies
Read the file on PC2: `tcpdump -nn -r first.pcap`, then again with `-v` (each packet's IP header) and with `-e` (its MAC addresses). Then write only the echo replies to a file of their own: `tcpdump -nn -r first.pcap -w replies.pcap 'icmp[icmptype] == icmp-echoreply'`. Check it yourself: `tcpdump -nn -r replies.pcap` has echo replies and nothing else.

> First **ARP**: SRV1 is on another network, so PC2 sends to its gateway
> and needs the gateway's MAC address: `ARP, Request who-has 192.168.1.1
> tell 192.168.1.20`, and R1's `Reply 192.168.1.1 is-at ...`. Then `ICMP
> echo request, id ..., seq 1` and the `echo reply` with the same id and
> sequence.
>
> `-v` shows the **TTL**. Linux starts at 64, Windows at 128, IOS at 255,
> and each router takes one: SRV1's replies arrive with `ttl 62`, two
> routers away. A TTL tells you who answered and how far away it is.
>
> Between them are frames nobody asked for: `STP 802.1d` every 2 seconds
> and `CDPv2` every 60, from SW1. Every capture has background.
>
> `-r` with `-w` reads a capture and writes what the filter keeps: how you
> cut a big capture down before you send it to someone. The filter is in
> single quotes so the shell leaves its brackets alone. `tshark -r
> first.pcap` shows the same packets in Wireshark's columns, and `-V`
> every field of each.

```hint
On PC2: tcpdump -nn -r first.pcap -w replies.pcap 'icmp[icmptype] == icmp-echoreply'
```

```check
# why: PC2's replies.pcap should hold SRV1's echo replies and nothing else
o=$(on PC2 'tcpdump -nn -r replies.pcap'); echo "$o" | grep -q 'ICMP echo reply' && ! echo "$o" | grep -q 'echo request\|ARP\|STP\|CDP'
```

```solution
netsim exec PC2 "tcpdump -nn -r first.pcap -w replies.pcap 'icmp[icmptype] == icmp-echoreply'"
```

## Copy it to your computer
Log out of PC2 (`Ctrl-]`). In the lab's shell, copy PC2's file into this course's `captures/` folder: `netsim capture save captures/first.pcap PC2:first.pcap`. Check it yourself: `ls -l captures/` lists it.

> On a real server this is `scp pc2:first.pcap captures/`: you capture
> where the traffic is, and read it where Wireshark is. Wireshark,
> `tshark -r` and `termshark -r` open it. In cnotes, `:attach
> captures/first.pcap` (from a cnotes started in this folder) puts it with
> the lesson's note, and `V` on its line opens it.
>
> On your own computer, cnotes's `:capture` runs tcpdump on your real
> network card and keeps the `.pcap` with the note you are on.

```hint
netsim capture save captures/first.pcap PC2:first.pcap
```

```check local
# why: there is no capture in captures/first.pcap
test -s captures/first.pcap && [ "$(od -An -tx1 -N4 captures/first.pcap | tr -d ' ')" = d4c3b2a1 ]
```

```solution
netsim capture save captures/first.pcap PC2:first.pcap
```
