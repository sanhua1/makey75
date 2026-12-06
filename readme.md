# Makey75 V3

[English](readme.md) | [中文](readme_zh.md)

Makey75 V3 is an 83-key DIY mechanical keyboard powered by a Waveshare RP2040-Tiny. It supports QMK firmware and dynamic key remapping with VIA. The project includes PCB production files, a plate drawing, 3D-printable case files, firmware, and a component cost estimate. Two top-case variants are provided: one with a Touch ID cutout and one without.

> This project involves PCB soldering, 3D printing, and keyboard assembly, and is intended for makers with some hands-on experience. The Touch ID version requires you to source and transplant the relevant components yourself.

## Showcase

![Makey75 V3 finished keyboard](assets/makey75-v3-keyboard.png)

<p align="center">
  <img src="assets/makey75-v3-demo.webp" alt="Makey75 V3 demonstration" width="420">
</p>

## Project Video

Watch the [Makey75 V3 project introduction on Bilibili](https://www.bilibili.com/video/BV1ynuo6tEYG).

## Features

- 83-key layout
- 7 x 12 keyboard matrix
- Waveshare RP2040-Tiny controller
- Kailh hot-swap sockets
- QMK firmware
- Dynamic key remapping with VIA and 4 dynamic layers
- Optional case with or without Touch ID
- Gerber files, EasyEDA PCB project, BOMs, and plate drawing included

## Release Files

Production-ready and flashable files are located in the [`release`](release/) directory:

```text
release/
├── 3d_print/                         # Case and Touch ID STL files
│   ├── case_bottom.stl               # Keyboard bottom case
│   ├── case_top_with_touchid.stl     # Top case with a Touch ID/decorative insert area; a switch cannot be installed here
│   ├── case_top_without_touchid.stl  # Top case without a Touch ID/decorative insert area; a switch can be installed here
│   ├── touchid_bottom.stl            # Touch ID module bottom case
│   ├── touchid_top.stl               # Touch ID module top cover
│   ├── touchid_decoration.stl        # Base for the Touch ID-area decorative insert
│   └── touchid_decoration_example.stl # Example decorative insert for the Touch ID area
├── firmware/
│   ├── Makey75_V3_VIA.uf2            # QMK/VIA firmware
│   └── Makey75_V3_VIA.json           # VIA keyboard definition
├── pcb/
│   ├── bom/                           # Keyboard PCB and hub BOMs
│   ├── gerber/makey75_v3.zip          # USB hub (PCB2) Gerbers
│   └── jialichuang_eda/makey75_v3.epro2 # EasyEDA project file
├── plate/makey_75_plate.dwg           # Plate drawing
└── 物料成本.md                         # Build cost estimate
```

The [`release.zip`](release.zip) file in the repository root is an archive of the release files. Before using it, compare its contents with the [`release`](release/) directory to make sure it includes all the files you need.

## Build Process

1. A pre-exported Gerber archive is not included for the 83-key keyboard PCB. Open the [project file](release/pcb/jialichuang_eda/makey75_v3.epro2) in EasyEDA Pro, select `PCB1`, and use File → Export → PCB Fabrication File (Gerber). Use the newly exported ZIP to order the keyboard PCB. The existing [`makey75_v3.zip`](release/pcb/gerber/makey75_v3.zip) is only for the USB hub (`PCB2`); do not use it to order the keyboard PCB.
2. Purchase and solder the components listed in the BOMs under [`release/pcb/bom`](release/pcb/bom/).
3. Use [`release/plate/makey_75_plate.dwg`](release/plate/makey_75_plate.dwg) to manufacture the plate. If you need plate foam, you can also send this drawing to a custom foam vendor, who can add the required stabilizer cutouts. The FR4 plate I ordered cost CNY 35 per piece, while the plate foam cost CNY 20 per piece.
4. Select the appropriate top case from [`release/3d_print`](release/3d_print/) and print all required parts. Choose `case_top_without_touchid.stl` if you are not using Touch ID. Choose `case_top_with_touchid.stl` and print the required Touch ID parts if you are using Touch ID.
5. Install the RP2040-Tiny, switches, stabilizers, plate, and case, then complete the wiring and final assembly.
6. Flash the firmware using the instructions below, then test every key with VIA.

See [`release/物料成本.md`](release/%E7%89%A9%E6%96%99%E6%88%90%E6%9C%AC.md) for a detailed parts list and cost estimate. Prices are provided for reference only and may vary depending on manufacturing method, quantity, region, and time. The current estimate does not include switches or keycaps.

## Flashing the Firmware

The firmware is intended for:

- Waveshare RP2040-Tiny
- Makey75 V3 83-key PCB
- 7 x 12 keyboard matrix
- Dynamic key remapping with VIA

To flash the firmware:

1. Unplug the USB cable from the RP2040-Tiny.
2. Hold the **BOOT** button while reconnecting the USB cable.
3. Release **BOOT** when a drive named `RPI-RP2` appears on your computer.
4. Copy [`Makey75_V3_VIA.uf2`](release/firmware/Makey75_V3_VIA.uf2) to the `RPI-RP2` drive.
5. When copying is complete, the device will restart automatically and appear as a keyboard named `Makey75_V3`.

USB device information:

```text
Name: Makey75_V3
VID: 0x5348
PID: 0x7576
```

## Using VIA

1. Open [VIA](https://usevia.app) in Chrome or Edge.
2. Open VIA's settings, enable the **Design** page, and make sure “Use V2 definitions (deprecated)” remains disabled.
3. Load [`Makey75_V3_VIA.json`](release/firmware/Makey75_V3_VIA.json) on the **Design** page.
4. Go to the **Configure** page, authorize the device, and connect to `Makey75_V3`.
5. Remap your keys. Changes are saved directly to the keyboard, so you do not need to flash the firmware again.

If VIA cannot detect the keyboard, check that your browser supports WebHID, that the JSON definition was loaded correctly, and that `Makey75_V3` was selected in the system authorization dialog.

## Default Functions

- The physical `F19` key at the bottom left is mapped to `MO(1)` by default. Hold it to access function layer 1.
- Press `F19 + Esc` to enter the RP2040 bootloader for future firmware updates.
- VIA provides 4 dynamic layers.

## Source Files

- [`config.yaml`](config.yaml): Ergogen configuration with PCB net definitions
- [`layout.yaml`](layout.yaml): Readable and editable keyboard layout configuration
- [`footprints`](footprints/): Custom footprint scripts used by the project
- [`output/pcbs/main.kicad_pcb`](output/pcbs/main.kicad_pcb): Generated KiCad PCB
- [`output/outlines`](output/outlines/): Board outline files in SVG and DXF formats

Before regenerating the project, make sure Ergogen, KiCad, and the required script environment are installed locally. Existing output files can be processed for preview using [`scripts/preview.sh`](scripts/preview.sh).

## Notes

- Verify the PCB, Gerber files, plate dimensions, and case tolerances before placing any manufacturing orders.
- Before powering the keyboard for the first time, check for shorts, diode orientation, hot-swap socket solder joints, and controller wiring.
- You may need to adjust the 3D-printing parameters to account for material shrinkage and printer accuracy.
- Disassembling and installing Touch ID components may damage the hardware. Proceed at your own risk.

## Acknowledgments

This project uses the [QMK Firmware](https://qmk.fm/) and [VIA](https://www.caniusevia.com/) ecosystems.

For a reference video on Touch ID disassembly and assembly, see <https://www.youtube.com/watch?v=hz9Ek6fxX48>.
