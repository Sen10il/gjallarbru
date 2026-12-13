# Gjallarbrú

> *Gjallarbrú* is the bridge on the road to Hel in Norse myth. The dead cross it once.
> The giantess **Móðguðr** guards it and asks every traveller their business.

**Gjallarbrú is a one-way file drop with an off switch.**
A web portal on a VPS takes the files you upload. Then a Raspberry Pi at home wakes up, collects the files over a short-lived encrypted tunnel and writes them to a USB drive.
After that the Pi **burns the bridge**: it shuts down and its power is cut.
The files now sit on a USB drive with no power and no network, so nothing on the internet can reach them.

Status: **design phase**. No code yet. See [ROADMAP.md](ROADMAP.md).

## Why

- Save files to a place at home from anywhere in the world.
- The copy at home stays **offline** almost all the time. Ransomware, a stolen password or a hacked server cannot delete or encrypt a drive that has no power.
- Reuse spare hardware: the Pi is a Raspberry Pi 1 Model B.

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor U as Uploader
    participant P as Portal (VPS)
    participant M as Móðguðr (watcher Pi, always on)
    participant V as Vault Pi (normally OFF)

    U->>P: Upload files (HTTPS, one-time link)
    P->>P: Encrypt to Scotty's age public key, stage
    M->>P: "Any work?" (outbound poll, every N s)
    P-->>M: Yes: batch 42 is ready
    M->>V: Relay ON (power)
    V->>P: Boot, dial OUT: WireGuard tunnel
    V->>P: Pull batch 42 over the tunnel
    V->>V: Write to USB, verify SHA-256, sync
    V->>P: Receipt: batch 42 stored OK
    P->>P: Delete staged copy
    V->>V: Shut down (halt)
    V-->>M: "Halted" signal (GPIO)
    M->>V: Relay OFF: bridge burned
```

Main rules of the design:

1. **Nothing at home accepts an inbound connection.** Both Pis only dial OUT. Your router needs no open port.
2. **The VPS never holds a readable file.** The portal encrypts each upload to an [age](https://age-encryption.org) public key. The private key stays off the VPS, so the files on the USB drive are encrypted too.
3. **The Vault Pi is append-only.** It writes each batch to a new folder. It never deletes or overwrites a file because of a request from the VPS, so a hacked VPS cannot wipe the drive.
4. **The watcher can only switch power.** It never sees the files.
5. **Power off is the default.** If a step fails or times out, the watcher cuts power anyway.

Details: [docs/DESIGN.md](docs/DESIGN.md) · threats: [docs/THREAT-MODEL.md](docs/THREAT-MODEL.md) · parts: [docs/HARDWARE.md](docs/HARDWARE.md)

## Components

| Part | Where | Job |
|---|---|---|
| **Portal** | VPS, own subdomain, behind nginx + TLS | Upload page, one-time links, encrypt + stage, job queue, WireGuard endpoint |
| **Móðguðr** (watcher) | Always-on Pi at home | Poll the portal, switch the Vault Pi's power with a relay, enforce time-outs |
| **Vault Pi** | Raspberry Pi 1 Model B + USB drive, normally off | Boot, tunnel out, pull, write, verify, report, halt |
| *Later:* **the axe** | Servo or pogo-pin carrier | Physically pull the USB or power contacts |

## Security

This project is public, so the design must be safe when everyone can read the code ([Kerckhoffs's principle](https://en.wikipedia.org/wiki/Kerckhoffs%27s_principle)): only the keys are secret.
The repo never holds keys, real hostnames, IP addresses or tunnel settings. Real values live in config files with 600 permissions on each machine. Only `*.example` templates are committed.
To report a problem, see [SECURITY.md](SECURITY.md).
