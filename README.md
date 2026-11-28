# NavStarGPS.us — Open-Source GPS & WAAS Receiver Ecosystem

End-to-end L1 C/A GPS & WAAS/SBAS receiver built on the **BeagleV-Fire** (Microchip PolarFire SoC FPGA + RISC-V).

| Subsystem | Description | Documentation (Pages) | Source Code (Git) |
| :--- | :--- | :--- | :--- |
| **L1IFCape** | KiCad hardware design, schematics & BOM for the MAX2769 RF front-end cape | [git.navstargps.us/L1IFCape](https://git.navstargps.us/L1IFCape) | [github.com/WKyleGilbertson/L1IFCape](https://github.com/WKyleGilbertson/L1IFCape) |
| **L1IFGW** | PolarFire SoC FPGA gateware, 8-channel Verilog correlator IP & device-tree overlays | — | [openbeagle.org/KG/L1IFGW](https://openbeagle.org/KG/L1IFGW) |
| **SPC Kernel Driver (`spc`)** | Linux kernel top-half IRQ harvester, `/dev/spc` UAPI & GEM0 TSU 1PPS discipline | [git.navstargps.us/spc](https://git.navstargps.us/spc) | [github.com/WKyleGilbertson/spc](https://github.com/WKyleGilbertson/spc) |
| **L1IF Receiver (`rx`)** | Hard-RT C tracking daemon (`l1iftrkd`) & DO-229E C++ navigation engine (`rxsh`) | [git.navstargps.us/rx](https://git.navstargps.us/rx) | [github.com/WKyleGilbertson/rx](https://github.com/WKyleGilbertson/rx) |

[ L1 Antenna ]
        │  1575.42 MHz (GPS L1 C/A + WAAS/SBAS)
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. L1IFCape  (Hardware Cape — KiCad)                                    │
│    • MAX2769 RF Front-End  ──► 16.368 MHz sclk, 4.092 MHz IF, 2-bit I/Q │
│    • MAX31343 RTC + NVRAM  ──► I2C (UTC time & HotStartNavState)        │
│    • 24CS256 EEPROM        ──► I2C (Subframes 1–5 Ephemeris & Almanac)  │
└───────────────┬─────────────────────────────────────────┬───────────────┘
                │ 16.368 MHz Baseband I/Q                 │ I2C Bus
                ▼                                         │
┌─────────────────────────────────────────────────────┐   │
│ 2. L1IFGW  (PolarFire SoC FPGA Gateware — Verilog)  │   │
│    • spc.v (0x41600000) : 8-ch Correlator & 1PPS    │   │
│    • spc_snap_fifo.v    : 2 ms LSRAM Baseband Snap  │   │
│    • fft_acq_wrap.v     : 16K Hardware FFT Core     │   │
│    • GEM0 TSU 1PPS Gate : Hardware 1PPS ─► PTP TSU  │   │
└───────┬──────────────────────────┬──────────────────┘   │
        │ APB + 1 kHz MS_IRQ       │ UIO (/dev/uio0,      │
        ▼                          │      /dev/uio_snap)  │
┌──────────────────────────────┐   │                      │
│ 3. spc  (Linux Driver — C)   │   │                      │
│    • spc.ko (/dev/spc)       │   │                      │
│    • 1 kHz Top-Half ISR      │   │                      │
│    • Lock-free kfifo & IOCTL │   │                      │
│    • GEM0 TSU 1PPS Sync ─────┼───┼──► Linux PTP (ptp4l / phc2sys)
└───────────────┬──────────────┘   │                      │
                │ read / ioctl     │ mmap                 │
                ▼                  ▼                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 4. rx  (Receiver Software Stack — Pure C + C++17)                       │
│                                                                         │
│   ┌───────────────────────┐   /dev/shm/l1if_telemetry   ┌────────────┐  │
│   │ l1iftrkd (1 kHz RT C) │ ════► Telemetry SPSC ═════► │ rxsh (C++) │  │
│   │ 8x FLL/PLL/DLL Loops  │ ◄════  Command SPSC  ◄═════ │ FFT Acq,   │  │
│   └───────────────────────┘       (Lockless IPC)        │ Nav/WAAS,  │  │
│                                                         │ EKF PVT    │  │
│                                                         └─────┬──────┘  │
└───────────────────────────────────────────────────────────────┼─────────┘
                                                                │
                       ┌──────────────────────┬─────────────────┴─────────┐
                       ▼                      ▼                           ▼
               Ncurses 3-Page TUI    UDP 16368/16369/16367      1PPS & adjtimex()
               (Ch / PVT / SkyMap)   (JSON / 1 kHz Raw / C2)    Clock Discipline
```[cite: 1, 3, 4]
---

### Licensing & Commercial Integration
* **Open Source:** Hardware and gateware are licensed under **CERN-OHL-S-2.0**; the Linux kernel driver is licensed under **GPLv2**; receiver user-space software is licensed under **GPLv3** for open-source, academic, and personal use.
* **Commercial:** Commercial licensing is available for closed-source or proprietary product integration without reciprocal open-source obligations. Contact `contact@navstargps.us` for inquiries.
