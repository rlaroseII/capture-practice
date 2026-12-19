---
course: capture-practice
title: Packet capture practice
hosts: [LAB, R1, R2, ISP, ROGUE, SW1, PC1, PC2, SRV1]
device: lab/device
reset: lab/reset
diagram: lab/diagram
---
# Packet capture practice

Reading the wire to find out what is wrong, with the tools you would use
on a real network: **tcpdump** and **tshark** on a Linux machine, and
**Embedded Packet Capture** on a Cisco router. The routers, switches, PCs
and server are simulated on this computer by **netsim**, and take the same
commands: no virtual machines, and no root on your own computer.

Two lessons on capturing, then seven faults a capture finds: a client
with no DHCP address, names that do not resolve, replies that never come
back, refused against filtered against silence, a VLAN missing from a
trunk, a rogue DHCP server, and a routing loop. Each fault lesson
captures, reads what is (and is not) on the wire, fixes the device, and
captures again to see it work.

## Before the first lesson

1. In this course's folder: `lab/up`. It installs netsim if it is missing
   (it builds it from source, a few seconds, into `~/.local/bin`) and
   starts it.
2. `cnotes course .`

## How a lesson goes

- Each lesson loads its lab: the devices, the cables, what is configured,
  and what is broken. The drawing in the lesson is that lab; `M` draws it
  live.
- `$` opens **the lab's shell** beside the notes, in this folder. From
  there `netsim console PC2` logs you in to a Linux machine, as ssh would
  (`sudo tcpdump ...`, `kill %1`, `tcpdump -r`), and `netsim console R1`
  to a router (`enable`, `monitor capture ...`). `Ctrl-]` logs out and
  comes back. `netsim exec PC1 "ipconfig /renew"` runs one command on a
  device without logging in.
- The box says the task and how to check it yourself. The lesson's note,
  beside it, explains what to look for on the wire.
- Each step is checked every few seconds, on the capture files and the
  devices. Do it, and the box moves on. `h` gives a hint, then the
  solution.
- `netsim capture save captures/NAME.pcap PC2:NAME.pcap` copies a capture
  file off a lab machine (what `scp` would do); Wireshark, `tshark -r` and
  `termshark -r` open it.

> On your own network the commands are the same: tcpdump and tshark on
> your machines, EPC on your routers, and in cnotes `:capture` (`:help
> capture` has a filter for each of these faults). Only capture on
> networks you look after.
