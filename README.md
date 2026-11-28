# NavStarGPS.us — Open-Source GPS & WAAS Receiver Ecosystem

End-to-end L1 C/A GPS & WAAS/SBAS receiver built on the **BeagleV-Fire** (Microchip PolarFire SoC FPGA + RISC-V).

| Subsystem | Description | Documentation (Pages) | Source Code (Git) |
| :--- | :--- | :--- | :--- |
| **L1IFCape** | KiCad hardware design, schematics & BOM for the MAX2769 RF front-end cape | [git.navstargps.us/L1IFCape](https://git.navstargps.us/L1IFCape) | [github.com/WKyleGilbertson/L1IFCape](https://github.com/WKyleGilbertson/L1IFCape) |
| **L1IFGW** | PolarFire SoC FPGA gateware, 8-channel Verilog correlator IP & device-tree overlays | — | [openbeagle.org/KG/L1IFGW](https://openbeagle.org/KG/L1IFGW) |
| **SPC Kernel Driver (`spc`)** | Linux kernel top-half IRQ harvester, `/dev/spc` UAPI & GEM0 TSU 1PPS discipline | [git.navstargps.us/spc](https://git.navstargps.us/spc) | [github.com/WKyleGilbertson/spc](https://github.com/WKyleGilbertson/spc) |
| **L1IF Receiver (`rx`)** | Hard-RT C tracking daemon (`l1iftrkd`) & DO-229E C++ navigation engine (`rxsh`) | [git.navstargps.us/rx](https://git.navstargps.us/rx) | [github.com/WKyleGilbertson/rx](https://github.com/WKyleGilbertson/rx) |

---

### Licensing & Commercial Integration
* **Open Source:** Hardware and gateware are licensed under **CERN-OHL-S-2.0**; the Linux kernel driver is licensed under **GPLv2**; receiver user-space software is licensed under **GPLv3** for open-source, academic, and personal use.
* **Commercial:** Commercial licensing is available for closed-source or proprietary product integration without reciprocal open-source obligations. Contact `contact@navstargps.us` for inquiries.
