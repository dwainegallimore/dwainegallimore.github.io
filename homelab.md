---
layout: page
title: Homelab
permalink: /homelab/
description: "What runs at home, why I'd rather it ran here than in someone else's cloud, and how a couple of Raspberry Pis turned into a cluster, a rebuilt network and an AI that helps me fix it."
---

I want the things I rely on every day (storage, passwords, logins, music, films, the heating, the lights) to run in my house, on hardware I own, and keep working when the internet doesn't. Cloud is fine as a convenience. I just don't want to depend on it.

That's the idea. The rest of this page is how it got out of hand.

### At a glance

- **Compute:** a four-node Proxmox cluster, with Ceph storage shared across three of the nodes, plus Raspberry Pis for management and AI
- **Storage:** two NASes, around 22 TB, with a separate backup server
- **Network:** UniFi, a 2.5 GbE backbone, mostly PoE, a VLAN for each kind of traffic
- **Energy:** solar and a home battery, run by Home Assistant against a time-of-use tariff
- **Operations:** a private git repo of every decision, issue and change, maintained with Claude over MCP

{% include homelab-diagram.html %}

## It started with a Raspberry Pi

It always does. One Pi became two, then three. Shopping for a fourth, I asked myself why I wasn't just using a PC.

First I tried Kubernetes on the Pis. The Pis disagreed.

So I put Proxmox on an old mini PC. I already had a NUC, so naturally I built a cluster. A two-node cluster is mostly useless (neither node can outvote the other when something breaks) and I didn't want a Pi as the tiebreaker, so I bought another mini PC.

That was meant to be the end of it. Today it's three small-form-factor PCs running Ceph, and an old desktop tower that joined because it had room for the NAS drives. Most guests on the Ceph nodes restart elsewhere if one dies, and I can patch the cluster one node at a time. Only the NAS on the tower has to go down for its turn.

## The network rabbit hole

My old Asus gaming router ran OpenWrt and I'd pushed it as far as it would go. Fifty-odd IoT devices on one flat network wasn't going to work. What followed was an embarrassing number of routers:

- **Wi-Fi 6 mesh:** good coverage, no control. I couldn't even add an SSID.
- **A travel router:** surprisingly, VLANs and a proper guest network. As the main router, with the gaming router as an access point, it still wasn't enough.
- **UniFi:** after a lot of deliberation, a gateway, an access point and a small switch.

The day it arrived, the sheer amount to configure (and the mountain of tutorials) sent me to bed to calm down. Once I'd got to grips with it, every other router went, the ISP's included.

Then another access point. More switches. Then: why not make it all 2.5 GbE? I ran more Cat 7 through the walls and bought more switches. Who knew I'd own this much wired kit in this day and age.

Where it is now:

- **Speed:** 2.5 GbE backbone, multi-gig to the rooms that matter
- **Power:** almost everything on PoE
- **Storage traffic:** its own VLAN, firewalled so only a short list of devices can get in
- **Segmentation:** VLANs for management, storage, IoT, audio and working from home, the last tuned to keep a corporate VPN client happy
- **IoT:** locked down hard, with intrusion detection watching. That's how I found out my robot vacuum keeps trying to reach the gateway's admin page. Constantly. 🙄

## From a few containers to a home cloud

With the network sorted, I turned the boxes running Home Assistant and a few Docker containers into a full home cloud:

- **Storage:** about 22 TB across two NASes (one a box, one a VM), shared to every device in the house
- **Backups:** a separate backup server, with restores actually tested
- **Passwords and logins:** a self-hosted password manager, and single sign-on with passkeys
- **Media:** films, TV, and music that plays on speakers around the house
- **Home automation:** Home Assistant, with Zigbee and Matter devices
- **Local AI:** language models on the cluster and on a Pi

I'm not going into which software runs where, or how any of it is reached. Writing up the projects is the fun part. Publishing a map of the house isn't.

## Then Claude happened

My brother introduced me to Claude. I thought "meh", downloaded it anyway, and it was UniFi all over again: up for days that weekend.

Then I found MCP connectors, which let Claude talk directly to Home Assistant, Proxmox, the UniFi network and the NAS. Everything goes through scoped, mostly read-only accounts, so it can look before it touches. That changes troubleshooting:

- **A backup drive went missing.** Claude worked through Home Assistant's logs, then the VM on Proxmox (fine), then the network, and found the culprit: a NAS randomly dropping off the network and renegotiating at 100 Mb. It went back under warranty.
- **The kitchen light switch was flooding the Zigbee network** with a message every second, and every light in the house was getting slow to respond. Claude traced it to an undocumented heartbeat in the switch's firmware. With no firmware update available, it wrote a fix and loaded it into Zigbee2MQTT. (Full write-up coming.)

The part I didn't expect is the paper trail. The whole lab is documented in a private git repo that Claude reads at the start of every session and updates as we go: every decision (with the options I *rejected* and why), every open issue, the current state of every system. A hobby that lived in my head is now something I could hand to someone else.

## Taking home automation further

One Pi has an AI accelerator HAT, and there's an AI node on the cluster. Between them:

- **Solar battery charging** planned around half-hourly electricity prices, then rethought when I changed tariff
- **A local AI assistant with a personality**, wired into Home Assistant, that answers questions about the house and controls it. Its role model is Marvin, the Paranoid Android from *The Hitchhiker's Guide to the Galaxy*: a brain the size of a planet, and I ask it to turn the lights off.
- **An energy dashboard with information overload**, down to what the server rack costs per day
- **A lighting engine** that runs every room from one blueprint and follows the sun

The stories behind these, dead ends included, are going up on the [projects](/projects/) page as I write them.
