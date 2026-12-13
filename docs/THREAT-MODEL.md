# Threat model

Draft v0.1, 13 Dec 2026.

## Assets

1. The files on the USB drive (main asset).
2. The files while they are staged on the VPS.
3. The home network.
4. The VPS.

## Threats and controls

| # | Threat | Control |
|---|---|---|
| T1 | Attacker scans the home IP and reaches the Pis | No inbound ports. Both Pis only dial out (D1). |
| T2 | VPS is hacked: attacker reads staged files | Files are `age`-encrypted on arrival. The private key is offline (D3). Browser-side encryption removes the plain-text window entirely (OPEN). |
| T3 | VPS is hacked: attacker deletes or encrypts the vault | The Vault Pi only pulls. It never deletes or overwrites (D5). It accepts no commands. |
| T4 | VPS is hacked: attacker sends a malicious "file" or path | Pi checks file names (no `..`, no absolute paths, safe character set), sizes and SHA-256. Pi never executes files. Drive mounted `noexec`. |
| T5 | VPS is hacked: attacker uses the tunnel to attack the home LAN | WireGuard `AllowedIPs` on the Pi = the portal's tunnel address only. Pi firewall drops all forwarding. Pi on its own VLAN or guest network (recommended). |
| T6 | VPS is hacked: attacker keeps the Pi powered on | Móðguðr enforces hard time-outs and cuts power anyway (D6). |
| T7 | Anyone on the internet uploads junk or illegal content | One-time links with expiry and size cap. Rate limits in nginx. No anonymous upload. |
| T8 | Upload link leaks | Single use, short expiry, Scotty can revoke. |
| T9 | Power cut damages the SD card or the drive | Read-only root. Halt before the cut. ext4 journal + `sync`. |
| T10 | Watcher Pi is hacked | It can only switch power and see job ids. It has no file key and no vault tunnel key. |
| T11 | USB drive is stolen from the house | Files are `age`-encrypted. **OPEN:** also LUKS on the drive. |
| T12 | Secrets leak through this public repo | `.gitignore` first, `gitleaks` before every commit, `*.example` templates only. If a secret leaks: rotate it. |
| T13 | Lost private key = lost data | Keep the `age` key in Scotty's password manager plus one paper or offline copy. |

## Out of scope (for now)

- A physical attacker inside the house.
- Side channels, for example traffic timing.
