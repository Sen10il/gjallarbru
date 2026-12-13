# Design

Status: draft v0.2, 13 Dec 2026. Decisions marked **OPEN** are not made yet.

## 1. Purpose and goals

Gjallarbrú lets a person who may be in danger or in distress move files to a place far away from them. The copy is then removed from the internet. See [the README](../README.md#who-it-is-for).

- G1. Upload one file or many files from any browser, anywhere, with no account and no app.
- G2. The files end up on a USB drive at a guardian's home.
- G3. After a transfer, the USB drive has no power and no network ("burn the bridge").
- G4. No inbound port on the home network.
- G5. A hacked VPS cannot read, change or delete files that are already on the USB drive.
- G6. The sender's link and the portal give no record of past uploads.
- G7. Runs on a Raspberry Pi 1 Model B (ARMv6, 700 MHz, 512 MB RAM, 100 Mbit/s Ethernet shared with USB).

Not goals (for now): sync, two-way access, download from the vault over the internet.

## 2. Components

### 2.1 Portal (VPS)

- Its own subdomain, nginx reverse proxy, Let's Encrypt TLS.
- Small web app as a systemd service under its own user, with `MemoryMax=` and file-size limits (this VPS had an OOM outage on 4 Dec 2026).
- **Upload access:** one-time upload links that the guardian makes (token, expiry, maximum size). No open public upload. **OPEN (D7).**
- **Encrypt on arrival:** each file is streamed through `age` to the vault's public key (recipient). Plain text never goes to disk. **OPEN (D10):** encrypt in the browser instead, so the VPS never sees plain text.
- **No history for the sender:** after an upload, the page shows only "received". The link is then dead.
- **Staging:** `batch-<id>/` with the encrypted files and a `manifest.json` (sizes, SHA-256 of the ciphertext, random file ids; original names inside the encrypted data only).
- **Job flag** for Móðguðr: `GET /jobs` over HTTPS with a per-device token. The answer is only yes or no.
- **Batch download + receipt:** only over the WireGuard interface, only for the vault's peer address.
- A staged batch is deleted after a valid receipt. A batch that is never collected expires after N days, and the guardian gets an alert.

### 2.2 Móðguðr (watcher)

Why it exists and why it is a microcontroller: [WATCHER-ANALYSIS.md](WATCHER-ANALYSIS.md).

- Always on. Recommended: an ESP32 with wired Ethernet on the home-lab switch. Prototype: an ESP32 on Wi-Fi.
- Outbound HTTPS poll every N seconds (**OPEN:** N; start at 60 s). It checks the portal's certificate.
- On "yes": one short pulse on the latch ON input. Then a cool-down (start value: 10 min).
- It has no file key, no WireGuard key, no shell and no remote update. Firmware is updated by USB cable only.

### 2.3 Power latch and hardware time-out

- A latching power switch sits between the 5 V supply and the vault.
- ON input ← watcher pulse.
- OFF input ← vault `gpio-poweroff` pin OR hardware time-out (start value: 30 min).
- The time-out circuit does not depend on the watcher or on the vault's software. **OPEN (W1):** its type.

### 2.4 Vault Pi

- Raspberry Pi 1 Model B, Raspberry Pi OS Lite 32-bit (armhf).
- **Read-only root file system** (overlayfs), so that a power cut cannot damage the SD card.
- Boot service, in order:
  1. Mount the USB drive (ext4, `nosuid,nodev,noexec`).
  2. Bring up WireGuard to the VPS (outbound UDP). The vault has its own key pair.
  3. Ask the portal for batches. If there are none, go to step 8.
  4. Download each batch. Check SHA-256 against the manifest.
  5. Write to `/vault/<UTC date>/batch-<id>/`. Never overwrite. Never delete.
  6. `sync`, then read the files back and check SHA-256 again.
  7. Send a receipt (batch id + hashes) to the portal.
  8. Take WireGuard down, unmount the drive, `poweroff`. The `gpio-poweroff` pin then switches the latch OFF.
- It accepts no commands from the VPS. It only pulls data. SSH is off, or LAN-only with key login for maintenance.

### 2.5 Fallback: timer mode

With no network watcher, a hardware timer starts the vault every N hours. The vault does the same boot service. This is slower, but no device at home is online all the time. **OPEN (W3).**

### 2.6 Later: the axe

A servo or a linear actuator that pulls the USB plug or lifts pogo pins off the power pads. It gives a visible, physical air gap that does not depend on a switch contact.

## 3. Transfer sequence

See the diagram in the [README](../README.md#how-it-works).

## 4. Decisions

| # | Decision | Status |
|---|---|---|
| D1 | Home side dials OUT only. No port forward. | Decided |
| D2 | Tunnel = WireGuard, vault as the client. Alternative: HTTPS with mutual TLS (no new UDP port on the VPS). | Proposed |
| D3 | Files encrypted with `age` before staging. The private key is never on the VPS or at home online. | Proposed |
| D4 | Store-then-forward. The upload finishes at once. The sender does not wait for the vault to boot. | Proposed |
| D5 | Vault is append-only. | Decided |
| D6 | Power off is the default on any failure or time-out. | Decided |
| D7 | Upload access: one-time links. | OPEN |
| D8 | Subdomain name. | OPEN |
| D9 | Licence (public repo). | OPEN |
| D10 | Browser-side encryption. | OPEN |
| D11 | A watcher is needed. The vault cannot be its own watcher, because it would be online all the time. | Decided ([analysis](WATCHER-ANALYSIS.md)) |
| D12 | The watcher only sends a start pulse. The vault cuts its own power. A hardware time-out is the backstop. | Proposed |
| D13 | Watcher = ESP32 with wired Ethernet. ESP32 on Wi-Fi for the prototype. Arduino AVR rejected (no TLS). | Proposed |
| W1-W4 | Time-out circuit, cool-down, timer mode, Ethernet ESP32 board. | OPEN ([analysis](WATCHER-ANALYSIS.md#open-items-from-this-analysis)) |

## 5. Limits (estimates, to be measured)

- Pi 1 B throughput: estimate 2-5 MB/s, because Ethernet and USB share one USB 2.0 bus and WireGuard runs on a single 700 MHz core. 1 GB ≈ 4-8 min (estimate).
- VPS staging space and RAM are limited. Set a maximum batch size and stream uploads to disk.
