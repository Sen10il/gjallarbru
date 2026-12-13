# Hardware

Draft v0.2. Parts marked (TBC) are to be chosen. Why these parts: [WATCHER-ANALYSIS.md](WATCHER-ANALYSIS.md).

| Part | Qty | Notes |
|---|---|---|
| Raspberry Pi 1 Model B | 1 | The vault. |
| SD card, 8 GB+ | 1 | Read-only root. |
| USB drive | 1 | The vault drive. Capacity (TBC). A drive with its own power is better: the Pi 1 B USB ports supply little current. |
| 5 V supply, 2 A+ | 1-2 | Vault (through the latch), and the watcher if it is not PoE. |
| Latching power switch with separate ON/OFF logic inputs | 1 | TBC, for example Pololu Mini Pushbutton Power Switch. Check the current rating against the vault + drive load. A relay works too. |
| Hardware time-out circuit | 1 | TBC (W1): delay-off timer module, 555 timer, or a small microcontroller on the latched rail. |
| **Watcher, prototype:** ESP32 dev board (Wi-Fi) | 1 | Already owned. |
| **Watcher, final:** ESP32 + wired Ethernet | 1 | TBC (W4): ESP32 + W5500 SPI module, WT32-ETH01, or Olimex ESP32-POE (PoE power). |
| *Alternative watcher:* RP2040 + W5500 (for example W5500-EVB-Pico) | - | Works, but has no flash encryption. Second choice. |
| *Fallback watcher:* Raspberry Pi | - | Works. Larger attack surface. |
| Opto-isolator (optional) | 1 | Isolates the watcher line from the vault. |
| Ethernet cables | 2 | The Pi 1 B has no Wi-Fi. |
| *Later:* servo / pogo-pin carrier | 1 | "The axe": physical disconnect. |

**Rejected:** Arduino Uno/Nano (ATmega328) + Ethernet shield. It cannot run modern TLS.

## Pi 1 Model B notes

- ARMv6, single core, 700 MHz, 512 MB RAM (the early revision has 256 MB, so check the board).
- Ethernet is on the USB bus, so the network and the drive share bandwidth.
- Use Raspberry Pi OS Lite **32-bit (armhf)**. The 64-bit OS does not run on a Pi 1. Check that the current release still supports ARMv6 before you flash it.
- WireGuard works on ARMv6. Measure throughput.

## Wiring (concept)

```
5 V PSU ──► latch IN
            latch OUT ──► Vault Pi 5 V

Watcher GPIO ──(pulse)──► latch ON
Vault GPIO (gpio-poweroff) ──► latch OFF ◄── hardware time-out
GND ◄──────────── common ────────────► GND
```

Pin numbers are chosen during the build.
