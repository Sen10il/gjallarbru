# Roadmap

Each phase ends with a test. Branch + pull request per phase.

## Phase 0: design (now)
- [x] Repo, README, design, threat model, hardware list
- [ ] Decide the OPEN items in [docs/DESIGN.md](docs/DESIGN.md#4-decisions)
- [ ] Licence
- [ ] Branch protection ruleset on `main`

## Phase 1: Vault Pi on the bench (no internet)
- [ ] Flash Raspberry Pi OS Lite 32-bit, read-only root
- [ ] Mount the USB drive, append-only writer, SHA-256 verify, read-back check
- [ ] `gpio-poweroff` halt signal
- [ ] Measure boot time and write speed

## Phase 2: Móðguðr + power
- [ ] Relay wiring, power-on / cut state machine, time-outs
- [ ] Test: Vault Pi hangs → power is cut on time-out

## Phase 3: Portal on the VPS
- [ ] Subdomain, nginx, TLS
- [ ] One-time upload links, size caps, rate limits
- [ ] `age` encryption on arrival, staging, manifest, expiry
- [ ] systemd service with `MemoryMax=`

## Phase 4: The bridge
- [ ] WireGuard: VPS endpoint, Vault Pi client, strict `AllowedIPs`
- [ ] Job poll (Móðguðr) → power on → pull → receipt → delete staged copy → halt → cut
- [ ] End-to-end test from a phone on mobile data

## Phase 5: Hardening
- [ ] Browser-side encryption (optional)
- [ ] Alerts to Scotty (batch stored, batch expired, time-out)
- [ ] Restore drill: decrypt a batch on a PC

## Phase 6: The axe
- [ ] Servo or pogo-pin physical disconnect
