---
course: capture-practice
title: Packet capture practice
hosts: [LAB, R1, R2, ISP, ROGUE, SW1, PC1, PC2, SRV1]
device: lab/device
reset: lab/reset
diagram: lab/diagram
---
# Packet capture practice

Reading the wire to find out what is wrong: captures on a lab of routers,
switches, PCs and a server simulated on this computer by **netsim**. No
virtual machines and no root: netsim captures on any port, keeps what
tcpdump's filters keep, shows it as Wireshark's tshark does, and saves
`.pcap` files Wireshark opens.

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
- `$` opens **the lab's shell** beside the notes, in this folder: captures
  start there (`netsim capture start PC1 eth0`), and so do commands on the
  devices (`netsim exec PC1 "ping 10.2.2.100"`). `netsim console R1` gives
  a device's own prompt, to configure it (`Ctrl-]` comes back).
- The box says the task and how to check it yourself. The lesson's note,
  beside it, explains what to look for on the wire.
- Each step is checked every few seconds, on the captures and the
  devices. Do it, and the box moves on. `h` gives a hint, then the
  solution.
- `netsim capture save captures/NAME.pcap` keeps a capture as a file;
  Wireshark, `tshark -r` and `termshark -r` open it.

> On your own network the same commands are tcpdump's and Wireshark's,
> and in cnotes `:capture` (`:help capture` has a filter for each of these
> faults). Only capture on networks you look after.
