# Hardware

Draft v0.1. Parts marked (TBC) are to be chosen.

| Part | Qty | Notes |
|---|---|---|
| Raspberry Pi 1 Model B | 1-2 | Vault Pi. A second one can be Móðguðr or a spare. |
| SD card, 8 GB+ | 2 | One for each Pi. Read-only root on the Vault Pi. |
| USB drive | 1 | The vault. Capacity (TBC). A drive with its own power is better: the Pi 1 B USB ports supply little current. |
| 5 V supply, 2 A+ | 2 | One for each Pi. |
| Relay module or logic-level MOSFET board, 5 V | 1 | Móðguðr switches the Vault Pi's 5 V. Opto-isolated module preferred (TBC). |
| Jumper wires | - | Relay control + "halted" signal (Vault Pi GPIO → Móðguðr GPIO, common ground). |
| Ethernet cables | 2 | The Pi 1 B has no Wi-Fi. |
| *Later:* servo / pogo-pin carrier | 1 | "The axe": physical disconnect. |

## Pi 1 Model B notes

- ARMv6, single core, 700 MHz, 512 MB RAM (the early rev has 256 MB, so check the board).
- Ethernet is on the USB bus, so network and drive share bandwidth.
- Use Raspberry Pi OS Lite **32-bit (armhf)**. The 64-bit OS does not run on a Pi 1. Check that the current release still supports ARMv6 before you flash it.
- WireGuard works on ARMv6 (kernel module in Raspberry Pi OS). Measure throughput.

## Wiring (concept)

```
5 V PSU ──► relay COM
            relay NO ──► Vault Pi 5 V in (micro-USB or GPIO 5 V pin)

Móðguðr GPIO (out) ──► relay IN
Vault Pi GPIO (gpio-poweroff) ──► Móðguðr GPIO (in, pull-down)
GND ◄──────────────────────────► GND (common)
```

Pin numbers are chosen during the build.
