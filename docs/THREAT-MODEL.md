# Threat model

Draft v0.2, 13 Dec 2026.

## Who we protect

- The **sender**: a person who may be in danger. They need to move files away from people who are looking for them.
- The **guardian**: the person who keeps the vault at home.

## Assets

1. The files on the USB drive (main asset).
2. The files while they are staged on the VPS.
3. The fact that the sender sent anything, and what they sent.
4. The home network and the VPS.

## Threats and controls

| # | Threat | Control |
|---|---|---|
| T1 | Attacker scans the home IP and reaches the vault or the watcher | No inbound ports. Both dial out only (D1). |
| T2 | VPS is hacked: attacker reads staged files | `age` encryption on arrival. The private key is never on the VPS (D3). Browser-side encryption removes the plain-text window (D10, OPEN). |
| T3 | VPS is hacked: attacker deletes or encrypts the vault | The vault only pulls. It never deletes or overwrites (D5). It accepts no commands. |
| T4 | VPS is hacked: attacker sends a malicious file or path | Vault uses its own file ids, checks sizes and SHA-256, never runs files. Drive mounted `noexec`. |
| T5 | VPS is hacked: attacker uses the tunnel to attack the home LAN | WireGuard `AllowedIPs` = the portal's tunnel address only. Vault firewall drops forwarding. Vault on its own VLAN (recommended). |
| T6 | Something keeps the vault powered on | The vault cuts its own power. An independent hardware time-out cuts it anyway (D12). The watcher cannot hold power on. |
| T7 | Anyone on the internet uploads junk or illegal content | One-time links with expiry and size cap. nginx rate limits. No anonymous upload. |
| T8 | Upload link leaks before use | Single use, short expiry, the guardian can revoke it. |
| T9 | Power cut damages the SD card or the drive | Read-only root. Halt before the cut. ext4 journal + `sync`. |
| T10 | Watcher is hacked | It can only send a start pulse (doorbell). Cool-down limits repeats. It has no file key and no tunnel key. Microcontroller: no shell, no SSH, no OTA updates. |
| T11 | Fake portal tells the watcher "yes" | Only a wasted boot. The vault trusts only the real portal through its WireGuard key. |
| T12 | Wi-Fi jamming or deauth stops the watcher | Wired Ethernet watcher (D13). Uploads wait encrypted on the VPS, then the guardian gets an alert. |
| T13 | USB drive stolen from the guardian's house | Files are `age`-encrypted. **OPEN:** also LUKS on the drive. |
| T14 | The sender is forced to get the files back or delete them | There is no remote way to reach the vault. The sender has no account and holds no key. |
| T15 | The sender's device is searched after the upload | The link is dead after use. The portal shows no history. **Not covered:** the original files, browser history and downloads on the sender's device. The README tells senders this. |
| T16 | Someone watches the sender's network | They can see the portal's address, but not the content (HTTPS). **OPEN:** a neutral subdomain name that does not reveal the purpose. |
| T17 | Secrets leak through this public repo | `.gitignore` first, `gitleaks` before every commit, `*.example` templates only. If a secret leaks, rotate it. |
| T18 | Lost private key = lost data | Keep the `age` key in the guardian's password manager, plus one offline copy. |

## Out of scope (for now)

- A physical attacker inside the guardian's house.
- An attacker who already controls the sender's device (malware, screen capture).
- Traffic analysis beyond T16.
