# Roadmap

Each phase ends with a test. Branch + pull request per phase.

## Phase 0: design (now)
- [x] Repo, README, design, threat model, hardware list
- [x] Watcher analysis: watcher needed, doorbell only, vault cuts its own power ([analysis](docs/WATCHER-ANALYSIS.md))
- [ ] Decide the OPEN items in [docs/DESIGN.md](docs/DESIGN.md#4-decisions) (D7-D10, W1-W4)
- [ ] Licence
- [ ] Branch protection ruleset on `main`

## Phase 1: Vault Pi on the bench (no internet)
- [ ] Flash Raspberry Pi OS Lite 32-bit, read-only root
- [ ] Mount the USB drive, append-only writer, SHA-256 verify, read-back check
- [ ] `gpio-poweroff` output
- [ ] Measure boot time and write speed

## Phase 2: Power latch + watcher prototype
- [ ] Latching power switch: start pulse → ON, `gpio-poweroff` → OFF
- [ ] Hardware time-out circuit (W1). Test: vault hangs → power is cut on time.
- [ ] ESP32 watcher on Wi-Fi (boards already owned): HTTPS poll with certificate check, start pulse, cool-down
- [ ] Test: watcher sends repeated starts → cool-down holds

## Phase 3: Portal on the VPS
- [ ] Subdomain (neutral name, see T16), nginx, TLS
- [ ] One-time upload links, size caps, rate limits, no history page
- [ ] `age` encryption on arrival, staging, manifest, expiry, alerts
- [ ] systemd service with `MemoryMax=`

## Phase 4: The bridge
- [ ] WireGuard: VPS endpoint, vault client, strict `AllowedIPs`
- [ ] Job flag → start pulse → pull → receipt → delete staged copy → halt → power off
- [ ] End-to-end test from a phone on mobile data

## Phase 5: Wired watcher + hardening
- [ ] Move the watcher to wired Ethernet on the home-lab switch (W4: ESP32 + W5500, WT32-ETH01 or Olimex ESP32-POE). Optional: RP2040 + W5500 as an alternative build.
- [ ] ESP32 flash encryption + secure boot
- [ ] Browser-side encryption (D10)
- [ ] Timer-only fallback mode (W3)
- [ ] Restore drill: decrypt a batch on a PC

## Phase 6: The axe
- [ ] Servo or pogo-pin physical disconnect
