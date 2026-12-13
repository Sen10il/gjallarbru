# Gjallarbrú

> *Gjallarbrú* is the bridge on the road to Hel in Norse myth. The dead cross it once.
> The giantess **Móðguðr** guards it and asks every traveller their business.

**Gjallarbrú is a one-way file drop with an off switch.**
You upload files from anywhere. They go to a USB drive in a safe place far away from you. Then that drive **turns off and leaves the internet.**

## Who it is for

Gjallarbrú is for a person who must keep files or information safe from people who want to find them.

For example: a person in danger or in distress needs to get evidence, records or other important files out of the place where they are. They send the files to a place that is **physically far from them**, and the copy is then **removed from the internet completely**.

- The person only needs a browser and a one-time upload link.
- The files are encrypted before they are stored.
- After the transfer, the drive has no power and no network connection. Nobody can reach the files remotely, **not even the sender**, so nobody can force the sender to bring them back.
- The upload link works once. The portal does not show what was uploaded before.

**Limits. Read these before you trust it with something important:**

- Gjallarbrú protects the copy that has arrived. It does not clean the sender's own device. Files, browser history and downloads can still be on that device.
- Someone who watches the sender's network can see that the sender visited the portal's address, but not what they uploaded.
- The person who holds the vault at home is the guardian of the data. Choose that person with care.
- This is a hobby project in its design phase. It has had no independent security review.

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor U as Sender
    participant P as Portal (VPS)
    participant M as Móðguðr (watcher, always on)
    participant V as Vault Pi (normally OFF)

    U->>P: Upload files (HTTPS, one-time link)
    P->>P: Encrypt to the guardian's age public key, stage
    M->>P: "Any work?" (outbound poll)
    P-->>M: Yes
    M->>V: Start pulse (doorbell only)
    V->>V: Power latch holds ON, hardware time-out starts
    V->>P: Dial OUT: WireGuard tunnel
    V->>P: Pull batch over the tunnel
    V->>V: Write to USB, verify SHA-256, sync
    V->>P: Receipt: batch stored OK
    P->>P: Delete staged copy
    V->>V: Halt, then cut its own power (latch OFF)
    Note over V: If anything hangs, the hardware time-out cuts power anyway
```

Main rules of the design:

1. **Nothing at home accepts an inbound connection.** The watcher and the vault only dial OUT. The router needs no open port.
2. **The VPS never stores a readable file.** The portal encrypts each upload to an [age](https://age-encryption.org) public key. The private key is never on the VPS or the Pis.
3. **The vault is append-only.** It never deletes or overwrites a file, so a hacked VPS cannot wipe the drive.
4. **The watcher is only a doorbell.** It can ask the vault to start. It cannot keep the vault on, read files or reach the vault over the network.
5. **The vault turns itself off,** and an independent hardware time-out turns it off if it hangs. Power off is the default.

Why a watcher, and why a microcontroller: [docs/WATCHER-ANALYSIS.md](docs/WATCHER-ANALYSIS.md)
Details: [docs/DESIGN.md](docs/DESIGN.md) · threats: [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md) · parts: [docs/HARDWARE.md](docs/HARDWARE.md) · plan: [ROADMAP.md](ROADMAP.md)

## Components

| Part | Where | Job |
|---|---|---|
| **Portal** | VPS, own subdomain, nginx + TLS | Upload page, one-time links, encrypt + stage, job flag, WireGuard endpoint |
| **Móðguðr** (watcher) | Home. ESP32 with wired Ethernet (recommended), ESP32 on Wi-Fi (prototype), or a Pi (fallback) | Poll the portal. Send a start pulse. |
| **Power latch + time-out** | Home, between the PSU and the vault | Hold power after the start pulse. Turn off when the vault says so, or when the time-out ends. |
| **Vault Pi** | Raspberry Pi 1 Model B + USB drive, normally off | Boot, tunnel out, pull, write, verify, report, halt, cut power |
| *Later:* **the axe** | Servo or pogo-pin carrier | Physically pull the USB or power contacts |

Status: **design phase**. No code yet.

## Security

This project is public, so the design must be safe when everyone can read the code ([Kerckhoffs's principle](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle)). Only the keys are secret.
The repo never holds keys, real hostnames, IP addresses or tunnel settings. Real values live in config files with 600 permissions on each machine. Only `*.example` templates are committed.
To report a problem, see [SECURITY.md](SECURITY.md).
