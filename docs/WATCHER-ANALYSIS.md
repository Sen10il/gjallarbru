# Engineering analysis: do we need a watcher?

13 Dec 2026. This note asks two questions:

- Q1. Is a separate watcher necessary, or can the vault Pi be its own watcher?
- Q2. If a watcher is necessary, what should it be: a Raspberry Pi, an ESP32, an RP2040 or an Arduino?

## Q1. Is a watcher necessary?

### The requirement that decides it

The purpose of Gjallarbrú is that the vault is **off**, with no power and no network, for almost all of its life.
A device that has no power cannot notice that a job is waiting. Also, the Raspberry Pi 1 Model B has no real-time clock, no wake-on-LAN and no low-power sleep mode.
So **something other than the vault must turn the vault on.**

### Options

| Option | How the vault starts | Vault offline when idle? | Delay to collect | Always-on device at home | Verdict |
|---|---|---|---|---|---|
| A. Vault is its own watcher | It never turns off. It polls the portal. | **No**, always on the network | Seconds | The vault itself | **Rejected.** It breaks the main goal: the data is reachable all the time. |
| B. Network watcher (recommended) | A watcher polls the portal and sends a **start pulse** | Yes | About 1-3 min (estimate: poll interval + Pi 1 boot) | The watcher only, which holds no data | **Recommended** |
| C. Timer only, no network watcher | A hardware timer starts the vault every N hours. The vault checks for work, then turns off. | Yes, except a short check every N hours | Up to N hours | None on the network | **Fallback mode.** It is good when nothing at home may be online, but it is slow. It also puts the vault online for every check, even when there is no work. |
| D. Cloud smart plug | A vendor's cloud app switches a plug | Yes | Seconds | A plug that a third party controls | **Rejected.** It puts trust in a third party's cloud and adds IoT risk. |

**Result: a watcher is necessary (option B).** Option C stays in the design as a no-network fallback.

### Who turns the power OFF? The vault does.

In the first draft, the watcher held the vault's power on and cut it at the end. That gave the watcher too much control. If the watcher was hacked, it could keep the vault on and online.

New design:

1. The watcher can only **press "start"**. It sends a short pulse to the ON input of a **latching power switch**.
2. The latch holds the power on. The watcher has no control after the pulse.
3. When the vault has finished, it halts. A GPIO pin (`dtoverlay=gpio-poweroff`) then pulls the latch's OFF input, and **the vault cuts its own power**.
4. An **independent hardware time-out** also pulls the OFF input after T minutes (start value: 30 min). It does not depend on the vault's software or on the watcher. If the vault hangs, the power still goes off.

So the watcher is a **doorbell**. It can only ask the vault to start. It cannot keep the vault on, read files, or reach the vault over the network.

Worst cases if the watcher is hacked:

- It presses start again and again. The vault boots, finds no job (the vault checks the portal itself, over its own authenticated tunnel), and turns off. Control: a minimum cool-down time in the vault firmware or in the time-out circuit (TBC).
- It never presses start. Uploads wait on the VPS (encrypted) and then expire. Scotty gets an alert. Fallback: timer mode C.
- A fake "yes, there is a job" answer from a spoofed portal only causes one wasted boot. The vault trusts only the real portal, through its WireGuard key.

So the watcher's credentials are **low value by design**.

## Q2. Which device should be the watcher?

The watcher needs to:

- reach the portal over **HTTPS** (TLS), outbound, once every N seconds;
- check the portal's certificate, so that a fake portal cannot be used;
- drive one 3.3 V output pin for a short pulse.

That is a small job. A microcontroller does it with a much smaller attack surface than Linux: no shell, no SSH, no packages to patch, and firmware updates only by USB cable.

| Candidate | Network | TLS possible? | Secrets protection | Attack surface | Verdict |
|---|---|---|---|---|---|
| Raspberry Pi (any) | Ethernet | Yes (full Linux) | SD card, readable if stolen | Large: OS, SSH, updates, SD wear | Works. Bigger than the job needs. Keep it as the fallback. |
| ESP32 on Wi-Fi (already owned) | Wi-Fi | Yes (mbedTLS in ESP-IDF / `WiFiClientSecure`) | Flash encryption + secure boot available | Small | **Good for the prototype now.** Risk: Wi-Fi jamming or deauth attacks (use WPA3 or protected management frames), and the Wi-Fi password is stored on the board. |
| ESP32 + wired Ethernet (W5500 SPI module, or a board with a LAN8720 PHY, for example WT32-ETH01 or Olimex ESP32-POE) | Ethernet | Yes (ESP-IDF supports TLS over Ethernet) | Flash encryption + secure boot available | Small | **Recommended final watcher.** It plugs into the home-lab switch. It does not depend on Wi-Fi. It can be powered by PoE (Olimex board). |
| RP2040 (Pico) + W5500 (for example W5500-EVB-Pico) | Ethernet | Yes, but tighter: 264 KB RAM is enough for one TLS session (mbedTLS / BearSSL in the arduino-pico core). More setup work. | **None.** The RP2040 has no flash encryption, so a stolen board gives up its token. (The RP2350 adds secure boot.) | Small | **Possible.** It is acceptable because the watcher token is low value. It is second choice after the ESP32. |
| Arduino Uno/Nano (ATmega328) + Ethernet shield | Ethernet | **No.** 2 KB RAM cannot run modern TLS. | None | Small | **Rejected.** It could only use plain HTTP over the internet, which can be read and faked. |

**Result: ESP32 + wired Ethernet is the recommended watcher.**

- Phase 2 prototype: an ESP32 on Wi-Fi, because you already have them.
- After that: move to wired Ethernet on the home-lab switch, with a W5500 module or an Ethernet ESP32 board.
- A Raspberry Pi watcher is still a working fallback.

### Electrical notes (concept)

- The latching power switch (TBC, for example the Pololu Mini Pushbutton Power Switch) has separate ON and OFF control inputs, which take a 3.3 V logic signal. Check the current rating against the Pi 1 B + USB drive load before you buy.
- Watcher GPIO → latch ON. Vault GPIO (`gpio-poweroff`) → latch OFF. Hardware time-out → latch OFF. All share a common ground.
- No relay is needed, but a relay still works if a latch is not available. Optional: an opto-isolator on the watcher line, so the watcher and the vault have no direct electrical link.

## Open items from this analysis

- W1. Hardware time-out circuit: a delay-off timer module, a 555 timer, or a small microcontroller powered from the latched rail.
- W2. Cool-down after a start, to limit repeated starts.
- W3. Timer-only mode C: is it needed for the first version?
- W4. ESP32 board for wired Ethernet: W5500 add-on, WT32-ETH01, or Olimex ESP32-POE.
