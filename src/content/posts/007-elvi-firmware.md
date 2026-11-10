---
number: 7
title: My Charger's Manufacturer Left. Its Certificate Didn't Get the Memo.
dek: EVBox is gone, my Elvi had an expiry date, and the firmware fix refused to install. A day of debugging later, the answer was my phone.
category: Homelab
kicker: Field report
date: 2026-11-10
readTime: 10
tags:
  - evbox
  - ocpp
  - firmware
  - wifi
  - steve
  - regret
editorNote: Ten minutes with a phone. I'm choosing not to do the maths on the rest.
draft: false
---

There's an EVBox Elvi on my wall. It charges the car. That is all I have ever wanted from it.

Then Everon, the backend that kept these chargers connected, wound down. Owners moved to third-party platforms: Tap Electric, Monta, Plugchoice, reev, E-Flux. I went with Tap. It was the easiest to set up, and the account is actually free. It speaks OCPP (the Open Charge Point Protocol, the standard language chargers use to talk to a management backend), and after the move nobody thought about the charger for months. Which is exactly how a charger should be.

## The deadline

It started with a small question. Do the self-signed certificates on these chargers expire?

I asked Claude. Claude searched, found that firmware *older* than v425 had already run into an expired certificate, saw that I was on v425, and told me I was fine. The newer v1 build was probably a minor revision.

It wasn't. EVBox's After Sales site has an article called "What is the latest firmware version for my station?", and it has a table:

| Firmware (Elvi / BusinessLine G4) | Certificate expiry |
|---|---|
| G4P0425B0425v1 | No expiry date |
| G4P0425B0425v0 | 29-Jan-2027 |
| G4P0424B0424v0 | 25-Apr-2025 |
| G4P0423B0423v0 | 23-Nov-2024 |
| G4P0422B0422v0 | 12-Oct-2024 |

Mine was `v0`. So the "minor revision" was the entire fix, and I had until 29 January 2027.

What happens after that date? For the older firmware, the secure WebSocket connection to the backend (`wss://`) simply stopped working because the TLS handshake failed. Charger offline. I didn't want to find out in February what mine would do.

## The obvious route

The plan was simple. Download `G4P0425B0425v1.evb` from After Sales, upload it to Tap, let Tap tell the charger to go get it. In OCPP terms: Tap sends an `UpdateFirmware` command with an FTP link, the charger downloads the file and installs it.

The charger said `Downloading`. Both connectors went `Unavailable`. Three minutes later it rebooted and proudly reported... `v0`. No `Downloaded`, no `Installing`, no `InstallationFailed`. Nothing.

The EVBox Connect app had an update option too. Also failed.

"Failed" is generous, by the way. Nothing on the charger or in the app told me anything. The only way to know was to dig through the OCPP log: a `DownloadFailed` in the FirmwareStatusNotification if I was lucky, or a BootNotification still reporting `v0` if I wasn't. Debugging something that fails without clear logging is its own special kind of fun.

Second try through Tap: `Downloading`, then `DownloadFailed` six minutes later. Six minutes for a 2.9 MB file. That number would come back.

## Ruling things out

So, one by one.

**Tap's FTP server.** I downloaded the file from my own PC with curl, in every FTP mode I could think of: extended passive, classic passive, single full-path request. Full file, every time, in seconds. Tap's server was fine.

**The modem.** The charger config showed `evb_UseModem` set to `true` and the old Tele2 M2M SIM still configured. Theory: the download goes over a slow, restricted 4G connection and the FTP transfer falls over. Claude advised against switching the modem off remotely, since getting it wrong could mean losing the charger until I was standing next to it with the Bluetooth app. Fair.

Then UniFi showed the charger as a plain WiFi client. 5 GHz, -72 dBm, about a third of its transmissions retried. (UniFi also thinks it's a ChargePoint. It isn't.) Claude first argued that the charger's daily traffic of 975 KB was smaller than the firmware file, so the download couldn't have gone over WiFi. Then I found the actual flow to Tap's FTP server: 3.35 MB in almost 6,000 small packets over nearly six minutes. About 9.5 KB/s. The download went over WiFi, and roughly the whole file arrived.

**The access point.** UniFi said a different AP was closer. I locked the charger to it and tried again. Failed again.

At this point the internet was the last suspect standing.

## Bringing the backend home

New idea: take the internet out completely. Run my own OCPP server and my own FTP server on the local network, point the charger at them, push the update over the LAN.

For the OCPP side I used [SteVe](https://github.com/steve-community/steve), an open-source OCPP server. For FTP, a single Python package called pyftpdlib, which turns any folder into an FTP server with one command. I put it all on my Windows PC rather than the NAS. Moving everything to the homelab meant more moving parts and SSH-ing into everything, and I wanted quick and dirty. This was a one-off, not a service.

It was not a clean install.

SteVe runs in Docker, built from source. The container went into a restart loop with `./mvnw: not found`. The file was right there. The problem: Git for Windows had helpfully converted the scripts to Windows line endings, and Linux didn't recognise them anymore. Cloning again with `core.autocrlf=false` fixed it.

Then Claude read the README, which says you must change the host to your server IP, and told me to put my PC's IP in the config. SteVe looped again. Inside a Docker container the server should listen on `0.0.0.0`, and the README's Docker section says exactly that. I pointed this out. Checking the file confirmed it. Reverted.

After that it actually worked. I pointed the charger at `ws://<pc-ip>/steve/websocket/CentralSystemService/` through the Connect app, rebooted it, and there it was in SteVe: a BootNotification from my own charger, on my own server. Pretty cool, honestly. (It did drop the connection every now and then with a polite "going away". Not my problem today.)

Update Firmware from SteVe. The charger said `OK`. The FTP log:

```
+00:00 192.168.1.235 FTP session opened
+00:00 USER 'anonymous' logged in
+06:11 RETR C:\fw\G4P0425B0425v1.evb completed=1 bytes=2952481 seconds=367.118
+06:11 FTP session closed
```

Every byte delivered. 367 seconds. On a local network with 3 ms latency.

The charger rebooted. `v0`.

## The conclusion that sounded right

The reasoning went like this. If the charger needs six minutes for 2.9 MB on a LAN, the slowness isn't the network, it's the charger's own FTP client. The file arrived completely, so the problem must come after delivery. The bootloader is probably rejecting the image: a signature check, a hardware mismatch, something we can't see. Network changes won't help.

Next steps: pull diagnostics from the charger, email After Sales, ask the community.

It sounded airtight. I believed it.

## Plan B

In the meantime I wanted a fallback for January. If the certificate breaks `wss://`, can the charger talk to Tap without TLS? Tap only hands out a `wss://` URL and I couldn't find documentation either way, so I just tried a WebSocket handshake with curl, using the plain `http://` version of the URL plus the WebSocket upgrade headers.

`101 Switching Protocols`. Tap's server accepts unencrypted `ws://`. I haven't checked with Tap whether that's supported on purpose, but the curl test says it works, for now at least. Other platforms like Monta and Plugchoice might offer the same route, but I haven't checked. Not great, but a safety net.

## The hotspot

Before settling for that, I asked two "out of the box" questions. Are we really sure the charger uses WiFi for the download? And if so, would a phone hotspot right next to it make a difference?

The answer: yes, it's certainly WiFi, the FTP log shows its WiFi address. And no, a hotspot won't help, because the file already arrives completely. The failure happens after delivery.

Logical. Well argued. Completely wrong...

About an hour later it was still bugging me. This was the last thing I could try before accepting unencrypted `ws://` as the plan. So I walked to the charger anyway, turned on the hotspot, switched the charger over, and pushed the update from Tap. A few minutes later:

```json
{
  "chargePointVendor": "EV-BOX",
  "chargePointModel": "G4E-WBO-M5320E",
  "firmwareVersion": "P0425B0425v1.260323_W6.0.0-050"
}
```

`v1`. Built 23 March 2026. No certificate expiry.

A full day of analysis. Ten minutes standing next to the charger with my phone.

## Why it worked (I think)

I can't prove this, so treat it as a theory.

The charger's FTP client is slow no matter what, so the whole download takes around six minutes. Somewhere in the download, verify and install chain there's probably a deadline, or very little tolerance for errors. My home WiFi reached the charger at -72 dBm with about 30% of transmissions retried. When the FTP server logs "completed", it means the server sent everything. It doesn't mean the charger received everything cleanly and in time. A phone a metre away gave it a strong, clean link, and that was enough, I guess?

Why did it also fail on my own LAN, with the server three milliseconds away? Same weak radio link. The LAN was never the bottleneck. The last few metres of air were.

## What stays with me

The piece of evidence that started all this, the expiry table, came from me, not from the AI's search. Claude was wrong four times in one day: "you're fine on v425", the 975 KB argument, the `server.host` advice, and the hotspot. To be fair, it corrected itself every time, and I would never have had SteVe running on Windows from zero that quickly without it. But the one test that actually fixed the problem was the one I got talked out of. And then did anyway. Seems like AGI isn't quite there yet ;)

The other thing: this charger is orphaned. The manufacturer is gone. And it was still completely debuggable, because it speaks an open standard. OCPP, SteVe, curl, an FTP server in one Python command, UniFi showing every packet. Without that, this would have been a very expensive countdown to February.

The charger is back on home WiFi, talking to Tap over `wss://`, with a certificate that doesn't expire and most importantly: it charges the car.

That is all I have ever wanted from it.

