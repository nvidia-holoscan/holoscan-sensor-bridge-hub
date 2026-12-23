# Ti375N1156 IMX219 FPGA Design

This project provides the Efinix Ti375N1156 FPGA design for the IMX219
Holoscan Sensor Bridge examples.

The RTL is in the `rtl/` directory. The Python build helpers are in the
`scripts/` directory.

## Tested Configuration

| Component | Version |
| --- | --- |
| Holoscan Sensor Bridge IP | Release 3.0.0 |
| Efinity | 2026.1.132 |
| Build host OS | Ubuntu 26.04.1 LTS |
| Board | Efinix Ti375N1156 |

## Hardware

- Efinix Ti375N1156 Development Kit
- Dual Raspberry Pi Camera Connector Daughter Card
- Raspberry Pi Camera Module 2
- QSFP+ to SFP+ AOC

Connections:

| From | To |
| --- | --- |
| Board P4 | Daughter Card J2 |
| Daughter Card FPC2 | Pi Camera V2 |
| Board J9 SFP+ | Host QSFP28 |

## Environment Setup

Install Efinity on Windows or x64 Linux.

Windows:

```bat
/path/to/efinity/bin/setup.bat
```

x64 Linux:

```sh
source /path/to/efinity/bin/setup.sh
```

## Build

From this project directory:

```sh
python3 scripts/full_flow.py
efinity
```

This repository does not include or redistribute the Holoscan Sensor Bridge RTL
(`nv_hsb_ip`). Obtain it separately from a compatible HSB release and follow
its licensing terms. **Before running `full_flow.py`, make the release's
`fpga/nv_hsb_ip` directory available at this project's `rtl/nv_hsb_ip`.**
The script needs to confirm the presence of the IP before generating the project.

Close the Efinity GUI before regenerating. `full_flow.py` retains a complete
backup of any existing generated project in a sibling `Ti375N1156_HSB.backup-*`
directory and restores it if generation fails. Backups and failed outputs are
not removed automatically and can require significant disk space. Project
symlinks and hard-linked files are not supported by this backup.

Open the generated `Ti375N1156_HSB/N1156_HSB.xml` project in Efinity.
Run synthesis, placement, routing, and bitstream generation.

## Program

Connect the computer to the board FTDI port. Program the board with
`SPI Active using JTAG Bridge` mode. Reload the FPGA from flash before running the camera test.

## Test

Refer to the
[IMX219 examples README](../../examples/ti375n1156dk-imx219-ex/README.md).

## Expected Output

LED1 through LED6 indicate:

| LED | Signal |
| --- | --- |
| LED1 | HSB initialization complete |
| LED2 | Camera MIPI vsync |
| LED3 | Ethernet TX activity |
| LED4 | Ethernet RX activity |
| LED5 | Sticky APB error |
| LED6 | PHY initialization complete |

After programming and reloading the FPGA, LED1 and LED6 stay on. With the
SFP+ cable connected to the host, LED3 blinks regularly while the board
sends enumeration traffic, and LED4 blinks briefly as the host replies.
LED2 and LED5 stay off until a camera application starts. While a camera
application is running, LED2 and LED3 blink rapidly. LED5 stays off unless
a SerDes or boot-ROM APB transfer fails.

## Limitations

- Supports a single IMX219 camera on `FPC2` in fixed 1920x1080 RAW10 mode.
- Uses a single 10GbE SFP+ host link (`J9`) with a static MAC address and
  board serial number (no external EEPROM).
- Requires Efinity 2026.1.132 on Windows or x86_64 Linux to build and program.
- LED5 (APB error) is sticky and requires a board reset to clear.

## License

Apache License 2.0. See [LICENSE](../../../LICENSE) for the license terms.
Copyright is retained by the respective owners as stated in each file's SPDX
header (Efinix Inc. and NVIDIA Corporation & Affiliates).

## Support

Maintainers: Tommy Leung ([@efx-cfleung](https://github.com/efx-cfleung)) and
Kevin Wong ([@efx-cywong](https://github.com/efx-cywong)).

Contact **<support@efinixinc.com>** for Efinix Holoscan support inquiries.
