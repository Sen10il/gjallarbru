# Design

Status: draft v0.1, 13 Dec 2026. Decisions marked **OPEN** are not made yet.

## 1. Goals

- G1. Upload one file or many files from any browser, anywhere.
- G2. The files end up on a USB drive at home.
- G3. After a transfer, the USB drive has no power and no network ("burn the bridge").
- G4. No inbound port on the home network.
- G5. A hacked VPS cannot read, change or delete files that are already on the USB drive.
- G6. Runs on a Raspberry Pi 1 Model B (ARMv6, 700 MHz, 512 MB RAM, 100 Mbit/s Ethernet shared with USB).

Not goals (for now): sync, two-way access, download from the vault over the internet.

## 2. Components

### 2.1 Portal (VPS)

- Its own subdomain, nginx reverse proxy, Let's Encrypt TLS.
- Small web app as a systemd service under its own user, with `MemoryMax=` and file-size limits (this VPS had an OOM outage on 4 Dec 2026).
- **Upload access:** one-time upload links that Scotty makes (token, expiry, maximum size). No open public upload. **OPEN:** link-only vs link + password.
- **Encrypt on arrival:** each file is streamed to disk and encrypted with `age` to the vault's public key (recipient). The plain file never touches disk, or is removed at once. **OPEN:** stream-encrypt in the app, or encrypt in the browser (better: the VPS never sees plain text).
- **Staging:** `batch-<id>/` with the encrypted files and a `manifest.json` (names, sizes, SHA-256 of the ciphertext).
- **Job API** (only reachable as below):
  - `GET /jobs` for Móðguðr (HTTPS, client certificate or bearer token). The answer is yes or no plus a batch id, nothing more.
  - Batch download + receipt: only over the WireGuard interface, only for the Vault Pi's peer address.
- Staged batch deleted only after a valid receipt from the Vault Pi. Staged batches expire after N days if never collected, and Scotty gets an alert.

### 2.2 Móðguðr (watcher Pi)

- Always on. A spare Pi (any model).
- Outbound HTTPS poll to the portal every N seconds (**OPEN:** N; start at 60 s). One kept-alive connection, no burst.
- Drives a relay (or MOSFET) on a GPIO pin that switches the Vault Pi's 5 V supply.
- Reads a second GPIO pin that the Vault Pi sets when it has halted (see 2.4).
- State machine with hard time-outs:

| State | Exit | Time-out (start values) |
|---|---|---|
| IDLE | job seen → POWER_ON | none |
| POWER_ON | Vault Pi reports "up" → TRANSFER | 5 min → CUT |
| TRANSFER | "halted" signal → CUT | 60 min → CUT |
| CUT | relay off, wait 10 s → IDLE | none |

- It holds no file key and no WireGuard key for the Vault Pi. It cannot read files.

### 2.3 Vault Pi

- Raspberry Pi 1 Model B, Raspberry Pi OS Lite 32-bit (armhf).
- **Read-only root file system** (overlayfs) so that a power cut cannot damage the SD card.
- Boot service, in order:
  1. Mount the USB drive (ext4, `nosuid,nodev,noexec`).
  2. Bring up WireGuard to the VPS (outbound UDP). The Vault Pi has its own key pair.
  3. Fetch the batch list, download each batch, check SHA-256 against the manifest.
  4. Write to `/vault/<UTC date>/batch-<id>/`. Never overwrite. Never delete.
  5. `sync`, then read the files back and check SHA-256 again.
  6. Send a receipt (batch id + hashes) to the portal.
  7. Take WireGuard down, unmount the drive, set the "halted" GPIO, `poweroff`.
- It accepts no commands from the VPS. It only pulls data. Its SSH server is off, or LAN-only with key auth for maintenance.

### 2.4 Halt signal

The Pi 1 B cannot cut its own 5 V supply. Options:

- a) `dtoverlay=gpio-poweroff` sets a pin when the kernel has halted. Móðguðr reads the pin and opens the relay. **Recommended.**
- b) Fixed delay after the receipt (simpler, less safe).

### 2.5 Later: the axe

A servo or a linear actuator that pulls the USB plug or lifts pogo pins off the power pads. It gives a visible, physical air gap that does not depend on a relay contact.

## 3. Transfer sequence

See the diagram in the [README](../README.md#how-it-works).

## 4. Decisions

| # | Decision | Status |
|---|---|---|
| D1 | Home side dials OUT only. No port forward. | Decided |
| D2 | Tunnel = WireGuard, Vault Pi as the client. Alternative: HTTPS with mutual TLS (no new UDP port on the VPS). | Proposed |
| D3 | Files encrypted with `age` before staging. The private key is never on the VPS or the Pis. | Proposed |
| D4 | Store-then-forward. Uploads finish at once. The transfer happens when the Vault Pi is up (about 1-2 min boot on a Pi 1). Live streaming to the Pi would make the uploader wait for the boot and fail if home is offline. | Proposed |
| D5 | Vault is append-only. | Decided |
| D6 | Power cut is the default on any failure or time-out. | Decided |
| D7 | Upload auth: one-time links. | OPEN |
| D8 | Subdomain name. | OPEN |
| D9 | Licence (public repo). | OPEN |

## 5. Limits (estimates, to be measured)

- Pi 1 B throughput: estimate 2-5 MB/s, because Ethernet and USB share one USB 2.0 bus and WireGuard runs on a single 700 MHz core. 1 GB ≈ 4-8 min (estimate).
- VPS staging space and RAM are limited. Set a maximum batch size and stream uploads to disk.
