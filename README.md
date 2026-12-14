# PicoLume Hardware

Hardware designs for the PicoLume wireless LED prop system. All designs are created in KiCad.

## Current Design

### [PicoLume_v5/](PicoLume_v5/) (Primary)

The current production control board designed to be installed on each prop in a synchronized wireless LED light show.

**Key Features:**

- **MCU & Flash:** RP2040 microcontroller with 16 Mbit (2 MB) QSPI flash (`W25Q16JVS`)
- **Radio:** RFM69HCW 915 MHz transceiver with both a U.FL coaxial connector and wire-antenna pin
- **Power Architecture:**
  - Battery/charger and external switch screw terminals (`J1`, `J3`) with dual Keystone `3544-2` blade-fuse holders (`U7`, `U8`) and resettable polyfuses (`F1`, `F2`)
  - 5V buck converter (`LMR51610YDBVR`) and 3.3V LDO (`RT9080-33GJ5`)
  - Automatic USB / battery 5V power mux (`LM66200DRLR`)
- **LED Output:** Screw terminal (`J7`) for addressable LED strips with a `74AHCT1G125` 5V level shifter on `GPIO14`
- **USB & Debug:** USB-C connector (`J13`), 4-pin USB breakout header (`J11`), and 3-pin SWD header (`J10`)
- **Display & Expansion:** 4-pin I2C header (`J2`) for a 0.91" OLED display and a 15-pin GPIO/ADC screw terminal (`J4`)
- **Controls & Mechanical:** `RUN`, `BOOTSEL`, and user (`GPIO3`) tactile buttons, onboard status LED, and four M3 mounting holes

**Included Files:**

- KiCad project, schematic, PCB layout, and design rules (`PicoLume_v5.kicad_*`)
- Local symbol/footprint libraries (`PicoLume.kicad_sym`, `PicoLume.pretty/`) and 3D models (`3D/`)
- Interactive BOM (`bom/ibom.html`) and fabrication outputs (`production/` — Gerbers, BOM, pick-and-place positions, and IPC netlist)

The PicoLume board is the core control component; a complete prop or transmitter setup also requires an enclosure, power source, LED strip, and antenna.

## Archived Designs

### [Legacy/](Legacy/)

Previous prototype and early production revisions kept for reference.

**Note:** These designs are superseded by `PicoLume_v5` and are not recommended for new builds.

| Folder | Description |
| ------ | ----------- |
| `Legacy/series-prop/` | Earlier `receiver-v0.1.0` and `remote-v0.1.0` RP2040 prop boards |
| `Legacy/v1/` | Initial RFM69-based prototype |
| `Legacy/v2/` | RP2040 prototype with Pi Pico footprint |
| `Legacy/v3/` | Refined RP2040 prototype |
| `Legacy/v4/` | RP2350 experiment |

## Related Repositories

- **firmware** — Arduino firmware for PicoLume receivers and transmitters
- **studio** — Show authoring and timeline editor application
- **website** — Documentation, online Studio editor, and downloads

## License

See [LICENSE](LICENSE) for details.
