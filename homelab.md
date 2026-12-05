---
layout: page
title: Homelab
permalink: /homelab/
description: "What runs at home, why I'd rather it ran here than in someone else's cloud, and how a couple of Raspberry Pis turned into a cluster, a rebuilt network and an AI that helps me fix it."
---

I want the things I rely on every day to live in my house, on hardware I own, and keep working when the internet doesn't. Storage, passwords, logins, music, films, the heating, the lights: wherever I can, those run locally. Cloud services are fine as a convenience. I just don't want to depend on them.

That's the idea. The rest of this page is how it got out of hand.

### At a glance

- **Compute:** a four-node Proxmox cluster of small-form-factor PCs with shared Ceph storage, plus a couple of Raspberry Pis for management and AI acceleration
- **Storage:** two NAS boxes, around 13 TB between them, with backups going to a separate backup server
- **Network:** UniFi throughout, a 2.5 GbE backbone, almost everything powered over PoE, and VLANs for each kind of traffic
- **Services:** storage, passwords, logins, media, music, home automation, local AI, all self-hosted
- **Energy:** solar panels and a home battery, managed by Home Assistant against a time-of-use tariff
- **Operations:** a private git repo that records every decision, issue and change, maintained with Claude over MCP

## It started with a Raspberry Pi

It always does. One Pi running a couple of things became two, then three. When I was shopping for a fourth, I stopped and asked myself why I wasn't just using a PC.

Before I got there, I tried Kubernetes on the Pis. The Pis disagreed.

So I picked up an old mini PC and put Proxmox on it. I already had a NUC, so naturally I tried to build a cluster. A two-node cluster turns out to be mostly useless, because neither node can outvote the other when something goes wrong, and I didn't want the Pis to be the tiebreaker. I bought another mini PC: two PCs and a NUC, and I had a cluster.

That was meant to be the end of it. It wasn't. Today it's four matching small-form-factor nodes with Ceph spread across them. Guests restart on another node if one dies, and I can patch the whole cluster one node at a time without anything going offline.

## The network rabbit hole

My old Asus gaming router had OpenWrt on it and I'd cranked it as far as it would go. It was bursting at the seams. Fifty-odd IoT devices on one flat network wasn't going to work.

What followed was an embarrassing number of routers:

- **A set of Wi-Fi 6 mesh routers.** Good coverage, no control. I couldn't add SSIDs, let alone build what I wanted.
- **A small travel router.** It turned out to support VLANs and a proper guest network. I thought I'd found it, until I tried running it as the main router with the gaming router as an access point. Not enough.
- **UniFi.** After a lot of deliberation: a UniFi gateway, an access point and a small switch.

The day it arrived I was so overwhelmed by how much there was to configure, and by the mountain of tutorials, that I literally had to go to bed to calm down. Once I'd got to grips with it, every other router went, the ISP's included.

Then it carried on. Another access point. More switches. Then the thought: why not make all of it 2.5 GbE? I'd already run network cable through the walls in places, so I ran more Cat 7 and bought more switches. Who knew I'd end up with this much wired kit at this point in history.

Where it is now:

- **Speed:** a 2.5 GbE backbone, with multi-gig links to the rooms that matter.
- **Power:** almost the entire network runs off PoE.
- **NAS traffic:** gets its own restricted VLAN, which can't reach the internet at all.
- **Segmentation:** separate VLANs for management, storage, IoT, audio and working from home. The work one is tuned to keep a corporate VPN client happy.
- **IoT:** locked down hard, with intrusion detection watching. Locking it down is how I found out my robot vacuum keeps trying to reach the gateway's admin page. Constantly. 🙄

## From a few containers to a home cloud

With the Wi-Fi tuned and flowing, I turned back to the little boxes that had been running Home Assistant and a few Docker containers, and built out the rest into a full home cloud:

- **Storage:** about 13 TB across two NAS boxes, shared to every device in the house
- **Backups:** a separate backup server, with restores actually tested
- **Passwords and logins:** a self-hosted password manager and single sign-on with passkeys
- **Media:** films, TV and a music library that plays on speakers around the house
- **Home automation:** Home Assistant, with Zigbee and Matter devices
- **Local AI:** language models running on the cluster and on a Pi

I'm deliberately not going into which software runs what, or how any of it is reached. Writing up the projects is the fun part; publishing a map of the house isn't.

## Then Claude happened

My brother introduced me to Claude. I thought "meh", downloaded it anyway, and then it was the UniFi experience all over again: I was up for days that weekend.

Then I found MCP connectors, which let Claude talk directly to the systems in the house. Another rabbit hole. Claude can now:

- read Home Assistant;
- see what's running on each Proxmox node;
- check the UniFi network and the NAS.

All of it goes through scoped, mostly read-only accounts, so it can look before it touches. That changes troubleshooting:

- **A backup drive went missing.** Claude checked Home Assistant's logs, then the VM on Proxmox (fine), then the network, and found the culprit. One of the NAS boxes was randomly dropping off the network and renegotiating at 100 Mb. It went back under warranty.
- **The kitchen light switch was flooding my Zigbee network with a message every second**, and every light in the house was getting slow to respond. Claude used Home Assistant and Proxmox to find the cause: an undocumented heartbeat in the switch's firmware. There was no update for the device, so it wrote a fix and loaded it into Zigbee2MQTT. Done. (Full write-up coming.)

The part I didn't expect is the paper trail. Everything in the lab is documented in a private git repo that Claude reads at the start of every session and updates as we go:

- every decision, with the options I *rejected* and why;
- every open issue;
- the current state of every system.

It's turned a hobby that lived in my head into something I could hand to someone else.

## Taking home automation further

One of the Pis now has an AI accelerator HAT, and there's an AI node on the cluster. Between them I've built:

- **Solar battery charging** that planned around half-hourly electricity prices, then got rethought when I changed tariff
- **A local AI assistant with a personality**, wired into Home Assistant, that can answer questions about the house and control it. Its role model is Marvin, the Paranoid Android from *The Hitchhiker's Guide to the Galaxy*: a brain the size of a planet, and I ask it to turn the lights off.
- **An energy dashboard with information overload**, down to what the server rack costs per day
- **A lighting engine** that runs every room in the house from one blueprint and follows the sun

The stories behind these, the dead ends included, are going up on the [projects](/projects/) page as I write them.
