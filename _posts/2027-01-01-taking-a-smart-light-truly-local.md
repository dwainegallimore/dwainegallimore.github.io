---
layout: post
title: "When Samsung started charging, I took my light truly local"
description: "A cloud API paywall left a smart flood light unable to switch on. Here's how I cut it off the cloud entirely with tuya-cloudcutter and drove it from Home Assistant over my own network — no vendor, no internet, no subscription."
categories: [homelab]
comments: false
keywords: "tuya, tuya-cloudcutter, smartthings, home assistant, local tuya, esphome, libretiny, bk7231, beken, de-clouding, smart home, homelab, iot local control"
---

One evening my shed flood light wouldn't turn on. Nothing was wrong with the light, the bulb, the wiring, or my network. The problem was a rate-limit error coming back from a cloud API — because Samsung had started charging for SmartThings API access, and the free tier I'd been riding on was now throttled.

That's the thing about a "smart" device that routes through a vendor cloud: the vendor can change the deal any time, and a light at the end of *my own garden* stops working because a server I don't own, in a country I don't live in, decided to say no. I'd been tolerating it. The paywall was the push I needed to do something I'd been meaning to do for a while: take the device **truly local** — no vendor cloud, no internet dependency, controlled entirely from Home Assistant on my own LAN.

This post is how I did it, and how you might too if you've got the same itch.

## Why "add it to Home Assistant" isn't automatically "local"

Plenty of Tuya-based devices (and this one is Tuya underneath, sold under a white-label brand) can be added to Home Assistant via the official Tuya integration — but that still talks to the Tuya cloud. If the cloud goes down, gets throttled, or starts charging, you're stuck again. You've changed the dashboard, not the dependency.

What I wanted was **local control**: Home Assistant talking straight to the device over my own network, with the internet unplugged entirely if need be.

There are two levels of "local" for these gadgets:

1. **Local Tuya** — the device keeps its original firmware but you talk to it directly over the LAN using its device ID and a "local key". No cloud round-trip. The catch: you normally need to extract that local key *from the vendor cloud*, which means a working app login and, for a lot of white-label brands, a developer account the vendor simply won't grant.
2. **Full custom firmware** — you replace the vendor firmware entirely (ESPHome, for example). Now there's no Tuya stack at all. This is the end goal, but it's a bigger job.

My device pairs only to its own white-label app, not the standard Smart Life / Tuya app, so the usual key-extraction routes were dead ends. I'd tried and failed before. Which is where a brilliant project comes in.

## tuya-cloudcutter: jailbreak without a screwdriver

[tuya-cloudcutter](https://github.com/tuya-cloudcutter/tuya-cloudcutter) exploits a Wi-Fi vulnerability in the **Beken BK7231** chips that sit inside a huge number of Tuya Wi-Fi devices. It lets you do two things **over the air, without opening the device**:

- **Cut** it from the Tuya cloud and hand it a fresh local key you control (so Local Tuya works with no vendor account), and/or
- **Flash** completely custom firmware like ESPHome.

It only works on BK7231T/BK7231N chips, so step one is knowing (or guessing) what's inside yours. The project maintains a big database of device "profiles". If your exact model is listed, great; if not — as with mine — you work through the profiles for your brand until one matches the firmware signature.

A few things worth knowing before you try it:

- **You need a Linux machine with a spare Wi-Fi adapter that supports AP mode**, ideally wired to the network so the Wi-Fi radio is free to be taken over for the attack. I didn't use a Raspberry Pi as the guides suggest — I repurposed a small management box I already run (an Intel NUC). Its onboard Wi-Fi card was sitting idle and supports AP mode, and because the box is on Ethernet, hijacking the Wi-Fi for the flash didn't drop my SSH session. If you've got any always-on Linux box with Wi-Fi, you may already own the rig.
- **The cut is one-way in practice.** Once it runs, the device is off the vendor cloud for good; there's no clean route back to stock. Decide you mean it before you start.
- **Signal strength matters more than you'd think.** These chips have tiny, weak radios. My first attempts kept connecting and then stalling mid-handshake, sitting around −75 dBm with heavy packet loss. The fix was dumb but decisive: physically move the flashing machine closer to the device. If you can, do the whole thing with the device and the machine on the same desk.
- **The "AP mode" dance is fiddly.** You power-cycle the device several times to get it blinking slowly, and you'll do it more than once per run. Patience.

The actual run is an interactive menu: pick your brand, pick a profile, put the device in pairing mode, and watch the log. When a profile matches, the device's own broadcast name changes as its keys get overwritten — that's your "it worked" signal. For me it was the fourth profile I tried (a *recessed downlight* profile, of all things, matching a flood light purely on firmware).

## Landing it in Home Assistant

With the device cut from the cloud, cloudcutter printed a freshly generated local key. From there, Local Tuya in Home Assistant is straightforward: the integration had already auto-discovered the device on the network, and I completed the setup manually with the device ID, its LAN address, protocol version 3.3, and that new local key. Picked the right device type (a standard RGBCW bulb — colour plus tunable white), named it, done.

Now there's a plain `light.*` entity in Home Assistant with full control — on/off, brightness, colour, colour temperature — and it answers instantly over the LAN. I tested it with the internet effectively irrelevant: off, on, colour, all local. Samsung's API, and its new pricing, no longer has anything to do with my garden.

## How you might do the same

If you've got a cloud-locked Tuya Wi-Fi device you want to free:

1. **Find the chip.** cloudcutter's detect step, or a teardown photo of your exact model online, will tell you if it's a Beken BK7231T/N. RTL8710-based devices are also covered; ESP-based ones run native ESPHome instead and don't need cloudcutter at all.
2. **Get a Linux box with AP-capable Wi-Fi**, wired to your network. Check for the adapter's AP support with `iw list` (look for "AP" under supported interface modes).
3. **Run tuya-cloudcutter**, work through your brand's profiles, and keep the device close to the machine.
4. **Add it to Home Assistant** with Local Tuya using the key cloudcutter gives you — or go straight to flashing ESPHome if you want no Tuya stack at all.

The payoff isn't just dodging a paywall. It's that the device now depends on nothing but electricity and my own network. No account, no subscription, no vendor in the loop that can change the terms.

## Where this goes next

Local Tuya gets me off the cloud, but the device is still running the vendor's firmware. The plan all along was to go **fully local** with ESPHome via LibreTiny — replace the firmware entirely so there's no Tuya code left on it, just a device that speaks to Home Assistant and nothing else. I've got the groundwork done (the cut is the hard part, and that's behind me), but the final flash needs the device right next to the flashing machine for a solid signal, so I've parked it for a daytime session rather than fighting −75 dBm at midnight.

That'll be a follow-up post. And this device is the pilot: once the full-local recipe is proven, the rest of my cloud-tethered Wi-Fi gadgets are getting the same treatment, one de-cloud at a time.

## Credit where it's due

I didn't do this one alone. I worked through the whole thing with Claude — Anthropic's coding agent — running in my homelab. It drove the flashing box over SSH, read the cloudcutter logs line by line, talked me through the power-cycle dance, spotted that the stall was signal strength and not a bad profile by pulling the live Wi-Fi station stats, and kept us moving through the dead ends when I'd have given up and gone to bed. The calls were mine and the garden is mine, but the patience and the log-reading were very much a team effort. Genuinely couldn't have landed it tonight without it.

*Follow-up to come: flashing the same light end-to-end with ESPHome.*
