# Picksmart 7.5-inch Double-Sided BLE ESL

Reverse-engineering and hardware reference for a **Picksmart 7.5-inch double-sided Bluetooth E-Ink conference/table display**.

This unit has been successfully reflashed with **ATC_BLE_OEPL** and both 7.5-inch E-Ink panels are working.

> [!IMPORTANT]
> Both screens currently display the **same image**.
>
> The hardware is physically dual-display, with one 7.5-inch panel on each side, but the current ATC_BLE_OEPL configuration drives them as duplicated displays. Independent images on the two panels have **not yet been implemented**.
>
> Separate chip-select and BUSY connections have now been confirmed by continuity testing. Each panel can be refreshed independently using ATC's **Test Config** command; normal image uploads still update both panels. Independent image delivery is not yet solved.

## Hardware

| Item | Details |
|---|---|
| Manufacturer | Picksmart |
| Product type | Double-sided Bluetooth E-Ink conference / table display |
| PCB marking | `PK_TL_ESL_V5.2_7.5inch` |
| MCU | `TLSR8250F512ET32` |
| Display panels | `2 × GDEY075Z08` |
| Resolution | `800 × 480` per panel |
| Display controller | `UC8179` |
| Display type | 3-colour E-Ink |
| Wireless | Bluetooth Low Energy / 2.4 GHz |
| External flash | `FM25Q16A` 16-Mbit SPI NOR flash |
| Firmware tested | `ATC_BLE_OEPL` v136 (25 November 2026 build) |
| Battery charger | `LP28021A` (board identification) |

## PCB layout and connector reference

![Simplified Picksmart PCB layout with annotated connectors and components](assets/picksmart_pcb_layout.svg)

*Component location guide for PCB revision `PK_TL_ESL_V5.2_7.5inch`, viewed from the component side with USB-C on the right. Based on the original photograph rotated 90° anticlockwise. Copper traces are intentionally omitted; this is not a schematic or a PCB routing diagram.*

| Connector / component | Location in diagram | Reference |
|---|---|---|
| 4-pin UART debug header | Upper header on left edge | [UART pinout and logging](#four-pin-uart-debug-header) |
| 5-pin SWS programming header | Below UART header on left edge | [SWS pinout and flashing](#programming-header) |
| 4-pin FPC | Below SWS header on left edge | Unknown function |
| Upper display FPC | Upper centre | [24-pin display signal mapping](#confirmed-dual-panel-wiring) |
| Lower display FPC | Lower centre | [24-pin display signal mapping](#confirmed-dual-panel-wiring) |
| 4-pin charger header | Right side, above battery connector | Traces to charging IC; individual pins not mapped |
| Battery connector | Right side, above USB-C | Battery power |
| USB-C | Right edge | Charging |
| Two buttons and charging LEDs | Lower left | [Buttons and charging LEDs](#buttons-and-charging-leds) |
| Empty 8-pin IC footprint | Below display connectors, adjacent to battery | Unpopulated; function unknown |

The square pads identify pin 1 on the UART and SWS headers. They face each other in this orientation. The physical upper/lower display connectors have not yet been assigned to the electrically identified Display A/B labels; the individual button and LED positions have not been assigned either.

[View the editable SVG diagram](assets/picksmart_pcb_layout.svg).

## Display behaviour

The device contains two separate **GDEY075Z08** E-Ink panels:

- one display on each side;
- each panel is `800 × 480`;
- both are currently driven with the same framebuffer/image;
- updating the display refreshes both panels;
- separate front/back images are not currently exposed by ATC_BLE_OEPL.

This is therefore currently treated as:

```text
800 × 480 image
       │
       ├── Front GDEY075Z08
       └── Rear  GDEY075Z08
```

This describes the current normal image-upload behaviour, not a hardware limitation.

### Confirmed dual-panel wiring

Both panels share the SPI clock, MOSI, D/C and reset signals. Each has its own chip-select and BUSY signal.

| Signal | Display FPC pin | Display A | Display B |
|---|---:|---|---|
| BUSY | 9 | `PC0 (0x0201)` | `PD4 (0x0310)` |
| RESET | 10 | `PB5 (0x0120)` | Shared |
| D/C | 11 | `PC1 (0x0202)` | Shared |
| CS | 12 | `PD2 (0x0304)` | `PC4 (0x0210)` |
| CLK | 13 | `PD7 (0x0380)` | Shared |
| MOSI | 14 | `PB7 (0x0180)` | Shared |

The CS and BUSY mappings were confirmed by continuity testing on the actual PCB. Display A/B are test labels, not a fixed front/rear orientation.

| Dedicated signal | TLSR8250 QFN-32 physical pin |
|---|---:|
| Display A CS (PD2) | 31 |
| Display A BUSY (PC0) | 20 |
| Display B CS (PC4) | 24 |
| Display B BUSY (PD4) | 1 |

### Independent refresh testing

Tested with ATC_BLE_OEPL v136 (25 November 2026):

| ATC field | Both panels | Display A only | Display B only |
|---|---|---|---|
| CS | PD2 | PD2 | PC4 |
| CSs | PC4 | None | None |
| BUSY | PC0 | PC0 | PD4 |
| BUSYs | PD4 | None | None |

- Using **Test Config** (`000F`) with either single-panel profile refreshes only the selected panel with the firmware's test screen.
- The temporary Display A profile remains visible in BLE configuration readback (`0011`) after disconnect/reconnect and normal image upload.
- Normal Home Assistant / OpenEPaperLink image uploads still refresh both panels, including after manually driving PC4 high before the upload.
- Saving configuration causes a reboot and a startup screen. Temporary configuration switching also draws a test screen.
- Independent normal image uploads remain unresolved; no PCB modification was necessary for the independent test-screen refreshes.

The experimental Home Assistant test integration is maintained separately at https://github.com/mukw-labs/picksmart-ha.

## Programming header

The five-pin header on the left edge of PCB revision:

```text
PK_TL_ESL_V5.2_7.5inch
```

was mapped by continuity testing against the TLSR8250.

With the PCB oriented normally and the **square pad at the top**:

```text
TOP

1  ■  VCC
2  ●  RESETB
3  ●  GPIO / TEST
4  ●  SWS
5  ●  GND

BOTTOM
```

### Header mapping

| Header pin | Signal | MCU connection | Notes |
|---|---|---|---|
| 1 | VCC | Power rail | 3.3 V only |
| 2 | RESETB | TLSR8250 pin 25 | Active-low reset |
| 3 | PD4 / BUSY2 | TLSR8250 pin 1 | Also connects to Display B BUSY (FPC pin 9); leave disconnected during flashing |
| 4 | SWS | TLSR8250 pin 5 | Telink single-wire programming |
| 5 | GND | Ground | Common ground |

### Typical SWS flashing connection

```text
Picksmart          USB-UART / Telink SWS programmer

Pin 4  SWS      -> TX / SWS
Pin 5  GND      -> GND
Pin 2  RESETB   -> RTS / Reset    (optional, but useful)
Pin 1  VCC      -> 3.3 V          (only if powering from programmer)
Pin 3  GPIO     -> Not connected
```

> [!WARNING]
> Do **not** apply 5 V to the programming header.
>
> If the board is already powered from its battery, avoid connecting a second power source unless you know the supplies can safely be tied together.

## Four-pin UART debug header

The four-pin through-hole header adjacent to the five-pin SWS programming header, near the TLSR8250, can be used to capture ATC firmware serial debug output. It is **not** the four-pin header near USB-C, which traces to the charging IC.

In the same orientation used for the five-pin programming header above, the UART header is above it and has its **square pad at the bottom**. Number from the square pad (pin 1):

```text
TOP (away from SWS header)

4  ●  GND
3  ●  PA0 (EPD ENABLE; leave disconnected)
2  ●  PB1 (UART TX)
1  ■  VCC

BOTTOM (towards SWS header)
```

| Header pin | Signal | MCU connection | Notes |
|---|---|---|---|
| 1 (square) | VCC | Power rail | Leave disconnected when using battery power |
| 2 | UART TX | PB1 (TLSR8250 pin 6, `0x0102`) | Connect to USB-UART adapter RX; logging verified |
| 3 | EPD ENABLE | PA0 (TLSR8250 pin 3, `0x0001`) | Alternate UART RX function is not used here; leave disconnected |
| 4 | GND | Ground | Connect to USB-UART adapter GND |

### UART logging

In the ATC uploader, set **UART TX Pin** to `PB1 (0x0102)` in the hardware configuration and save/apply it. Use a 3.3 V logic-level USB-UART adapter. For logging with the display powered by its own battery, only two connections are required:

```text
Picksmart UART header         USB-UART adapter
Pin 2 (PB1 / TX)          ->  RX
Pin 4 (GND)               ->  GND
```

Leave adapter TX, VCC, RTS and DTR disconnected. Do not drive PA0: it controls the display enable signal. This is a receive-only logging connection, not the SWS flashing connection.

Serial settings tested successfully: **1,000,000 baud, 8N1, no hardware or software flow control**. On Linux, adjust the serial device path if necessary:

```bash
sudo stty -F /dev/ttyACM0 1000000 raw -echo cs8 -parenb -cstopb -crtscts -ixon -ixoff -hupcl
sudo cat /dev/ttyACM0 | tee picksmart-uart.log
```

UART output was verified with the earlier ATC firmware; the pin assignment is also present in the v136 configuration. Bidirectional UART communication has not been tested.

## ATC_BLE_OEPL hardware configuration

The following configuration has been used successfully with this device.

### Display settings

| Setting | Value |
|---|---|
| Special Screen Type | `Dynamic (HW Config Tab)` |
| OEPL Type (Hex) | `0055` |
| Controller | `UC` |
| Width | `800` |
| Height | `480` |
| Width Offset | `0` |
| Height Offset | `0` |
| Colours excluding white | `2` |
| Invert W/H for BLE | Off |
| Invert W/H Display | Off |
| Invert Black | Off |
| Invert 2nd Colour | Off |
| GUI Rotation (v136) | `180` (current orientation; adjust to suit installation) |

### EPD pinout

EPD Pinout: enabled.

| Function | ATC_BLE_OEPL setting |
|---|---|
| RESET | `PB5 (0x0120)` |
| DC | `PC1 (0x0202)` |
| BUSY | `PC0 (0x0201)` |
| BUSYs | `PD4 (0x0310)` |
| CS | `PD2 (0x0304)` |
| CSs | `PC4 (0x0210)` |
| CLK | `PD7 (0x0380)` |
| MOSI | `PB7 (0x0180)` |
| ENABLE | `PA0 (0x0001)` |
| ENABLE1 | `None (0x0000)` |
| FLASH_CS | `None (0x0000)` |
| Invert ENABLE Pin | Off |

### Pull configuration

| Setting | Value |
|---|---|
| Pull CFG Sleep | `Pullup 1M` |
| Pull ENABLE | `Pullup 1M` |
| Pull ENABLE Sleep | `Pullup 1M` |

### Other pins

| Function | Setting |
|---|---|
| ADC Pin | `PB0 (0x0101)` |
| UART TX Pin | `PB1 (0x0102)` for UART logging (optional) |
| LED Pinout | Disabled (charging LEDs are not MCU-controlled) |
| NFC Pinout | Disabled (hardware not confirmed) |
| External Flash Pinout | Disabled (external flash configuration not yet established) |

### Configuration screenshot

Current ATC v136 configuration, transcribed from the screenshot supplied on 30 November 2026. This SVG is a settings reference rather than the original screenshot.

![Current ATC_BLE_OEPL v136 hardware configuration](assets/atc_ble_oepl_hardware_config_v136.svg)

[Historical configuration screenshot](assets/atc_ble_oepl_hardware_config.png) (predates secondary CS and UART mapping).

## Buttons and charging LEDs

The two buttons and two indicator LEDs are located together on the device.

| Component | Connection / function | Verification |
|---|---|---|
| Button 1 | Reset; likely `RESETB` (MCU pin 25) | Pressing/holding the button restarts the device; direct continuity to RESETB not yet confirmed |
| Button 2 | `PA1 (0x0002)`, active high | BLE GPIO diagnostics show PA1 low at rest and high when held |
| LED 1 | Charging IC status output (CHRG function) | Red while charging; traced to charger IC, not an MCU GPIO |
| LED 2 | Charging IC status output (likely STDBY / charge complete) | Traced to charger IC; charge-complete behaviour and colour not yet observed |

> [!CAUTION]
> Do not configure PA1 as an output or drive it low/high while testing the button. It is a physical input. Leave the ATC LED GPIO configuration disabled.

The board's charging IC has been identified as LP28021A. Both LEDs trace to the charging circuit, so they are not available as normal Telink-controlled notification LEDs. The second LED's charge-complete function remains to be verified by observing a full charge.

ATC v136 does not currently expose a user-button setting in the hardware configuration interface. Reporting PA1 button events over BLE/Home Assistant remains untested.

## Firmware / image uploader

The browser-based ATC_BLE_OEPL image uploader is:

**https://atc1441.github.io/ATC_BLE_OEPL_Image_Upload.html**

This can be used to connect to a flashed tag over BLE and send images to the display.

ATC project / firmware resources:

- https://github.com/atc1441/atc1441.github.io
- https://atc1441.github.io/ATC_BLE_OEPL_Image_Upload.html

## Main components

### Telink TLSR8250F512ET32

The main MCU is:

```text
TLSR8250
F512ET32
```

The TLSR8250 is a low-power 2.4 GHz wireless MCU from Telink's TLSR825x family and provides the BLE radio and application processor.

The board uses the Telink **SWS / SWire** programming/debug interface.

### FM25Q16A

The SOIC-8 device below the MCU is marked:

```text
FM25Q16A
```

This is a **16-Mbit / 2 MB SPI NOR flash** device.

Its exact use in the original Picksmart firmware has not yet been fully documented.

### GDEY075Z08

The device uses:

```text
2 × GDEY075Z08
```

7.5-inch E-Ink panels.

Each panel is:

```text
800 × 480
```

and uses the **UC8179** controller family.

## Known state

### Confirmed

- Picksmart double-sided conference/table display.
- PCB revision `PK_TL_ESL_V5.2_7.5inch`.
- MCU is `TLSR8250F512ET32`.
- External flash is `FM25Q16A`.
- Two `GDEY075Z08` 7.5-inch panels.
- Resolution is `800 × 480`.
- Display controller is `UC8179`.
- ATC_BLE_OEPL can be flashed and run successfully.
- Both screens update successfully.
- Both screens currently duplicate the same image.
- Five-pin programming header mapping documented above.
- Four-pin UART debug header mapped; PB1 serial logging verified at 1 Mbaud.
- Separate CS and BUSY lines confirmed for both panels.
- Independent panel test-screen refresh confirmed with ATC v136.
- User button is PA1, active high; other button restarts the device.
- Both charging indicators are connected to the charging IC.

### Still to investigate

- Independent front/rear normal image uploads without unwanted test/startup screens.
- Original Picksmart factory firmware.
- Exact role of the external SPI flash.
- Direct reset-button connection to RESETB and final charge-complete LED behaviour.
- BLE user-button events and remaining power-management details.
- Original Picksmart BLE protocol and configuration process.

## Product family

The board comes from Picksmart's double-sided electronic conference / office signage range.

These devices were sold as battery-powered E-Ink nameplates / conference displays intended for applications such as:

- meeting rooms;
- boardrooms;
- conference tables;
- desk/name signage;
- schedules and booking information.

The exact commercial SKU for PCB revision `PK_TL_ESL_V5.2_7.5inch` has not yet been confirmed.

## Notes for other hardware revisions

Do not assume this pinout applies to every Picksmart 7.5-inch product.

Picksmart produced multiple:

- Bluetooth;
- Wi-Fi;
- base-station;
- single-sided;
- double-sided;

variants.

Always check the PCB revision and continuity-test the programming header before applying power or a programmer.

## Contributions

Additional reverse-engineering information is welcome, particularly:

- GPIO traces;
- original firmware dumps;
- independent dual-panel support;
- charging/power IC identification;
- original Picksmart protocol details;
- alternative firmware support.
