# CHANGELOG

**v0.4** adds support for the Adafruit Fruit Jam Touch Deck and the PicoPocket handhelds, extends the volume setting to more boards, and lets USB controllers recover by themselves when they briefly stop responding.

**pico-c64** is a Commodore 64 and Commodore 128 emulator for RP2350 boards (Raspberry Pi Pico 2 and variants),
based on the [esp32cbm](https://github.com/rlucencic/esp32cbm) emulation core by Robert
Lucencic. Programs, disk images, tapes and cartridges are loaded from an SD card, video and
audio go out over HDMI or DVI, and a USB keyboard works as the C64 keyboard.
Besides HDMI, LCD screens are supported, starting with the Fruit Jam Touch Deck and the PicoPocket handhelds.

[Binaries for every board configuration are at the end of this page](#downloads___).

# Getting started

1. Format an SD card as FAT32 (recommended) or exFAT and copy your C64 files (`.prg`, `.t64`,
   `.d64`, `.g64`, `.tap`, `.crt`) to `/roms/C64`. Subdirectories are supported.
2. Copy the C64 ROM files to `/roms/C64/bios` (or `/bios`): `c64basic.rom`, `c64kernal.rom`,
   `c64chargen.rom`, and `1541.rom` for the disk drive. For the Commodore 128 also
   `c128basic.rom`, `c128kernal.rom`, `c128chargen.rom`, `c128c64.rom` and `1571.rom`. They are
   not distributed with the emulator; without them nothing runs.
3. Pick the `.uf2` for your board from the [table at the bottom of this page](#downloads___),
   hold **BOOTSEL** while connecting the board over USB, and copy the file to the drive that
   appears.

[Full setup instructions are in the readme](https://github.com/PicoPlus-devel/pico-c64#getting-started).

> [!IMPORTANT]
> RP2350 only. The original Raspberry Pi Pico (RP2040) is not fast enough for the C64.

# v0.4

## What's new

- **Adafruit Fruit Jam Touch Deck.** The emulator now runs on an Adafruit Fruit Jam with the [Fruit Jam Touch Deck 2.8"](https://www.adafruit.com/product/6562) display instead of a monitor, with sound from the speaker or the headphone jack of the Fruit Jam. The Commodore 128 runs on it as well, with its 80-column screen shown at half its width. See [Fruit Jam Touch Deck](https://github.com/PicoPlus-devel/pico-c64#fruit-jam-touch-deck).
- **PicoPocket and PicoPocket Royale.** The emulator now runs on these handhelds (Raspberry Pi Pico 2 versions), using their own display, buttons and speaker. If the colors look wrong, switch on Invert Colors in the settings menu. See [PicoPocket and PicoPocket Royale](https://github.com/PicoPlus-devel/pico-c64/blob/main/README.md#picopocket-and-picopocket-royale).
- **USB controllers.** A USB controller that briefly stopped responding stayed unresponsive until it was plugged in again. It now recovers by itself.
- **Volume.** *Fruit Jam Volume Control* in the settings menu is now called *Volume* and also sets the level of the PicoPocket handhelds, the Feather RP2350 with the TLV320DAC3100 and the audio jack of the Olimex RP2040-PICO-PC. A short tune plays while it is selected, so you can hear the level.

# v0.3.1

## Changes

- Includes the changes of v0.3_bl below, which so far were only in pico-bootLoader's SD-card archive.
- The settings menu now marks SAVE with an asterisk when *Joystick port*, *Fast disk load*, *Keyboard layout* or *Machine* is changed, as it does for the other settings.

# v0.3_bl

This version is built for [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader) only, and is included in its SD-card archive. It has no release of its own: without pico-bootLoader, keep using v0.3.

## What's new

- **Attract mode.** pico-bootLoader's new attract mode can now start the emulator with a random program from `/roms/C64`. Press any button to play that program yourself.

## Changes

- Built with Pico SDK 2.3.1. This leaves a little more memory free, about 0.4 KB.
- On boards with HSTX video and no PSRAM, a progress bar is now shown while a cartridge (.crt) is written to flash, instead of a blank screen.

# v0.3

## What's new

- **Pico Computer 3.** The emulator now runs on the
  [Pico Computer 3](https://github.com/UKTailwind/Pico-Computer-3): HDMI, sound
  through HDMI or the audio jack, a USB keyboard and USB controllers on the USB-A ports, 8 MB of
  PSRAM, so the Commodore 128 runs as well, and NES or SNES controllers and a Wii Classic
  controller on the I/O header. The pin assignment may still change. See
  [Supported boards](https://github.com/PicoPlus-devel/pico-c64#supported-boards). Thanks to javavi.
- **PCB for the Waveshare RP2350-PiZero.** The emulator now runs on a PCB for the Waveshare
  RP2350-PiZero, designed by szuping: HDMI, sound through HDMI or the audio jack, a USB
  keyboard or a USB controller on the PIO-USB port, NES and SNES controller ports, and a socket
  for an ESP32 module that connects Bluetooth controllers through
  [BlueRetro](https://github.com/darthcloud/blueretro). With PSRAM soldered onto the
  RP2350-PiZero, the Commodore 128 runs as well. The PCB design is not yet available. See
  [Supported boards](https://github.com/PicoPlus-devel/pico-c64#supported-boards).
  **Known issue:** on this board, some TVs and monitors lose the picture for a few seconds at
  a time during play; others show it without interruption. This is a limitation of the
  RP2350-PiZero at 384 MHz, the clock this emulator needs.
- **New setting *Disable PSRAM*.** For testing on a board with PSRAM how the emulator runs
  without it; the Commodore 128 is then not offered. Saving a change restarts the board.
- **NES and SNES controllers on the controller ports are now read with the same timing as a
  real console**, on all boards. Thanks to javavi.
- Under pico-bootLoader, the settings menu entry that goes back to the bootloader is now called
  **Return to boot loader**.
- **Pico Computer 3** (updated 15 November 2026): the NES and SNES controllers on the I/O
  header moved to other pins. See
  [Pico Computer 3](https://github.com/PicoPlus-devel/pico-infonesPlus#pico-computer-3) in the
  pico-infonesPlus readme for the new pins, and download `picoC64_PicoComputer3_arm.uf2`
  again.

## Fixes

- **The picture no longer drops out in DVI mode.** On boards with HSTX video, with
  *Display Mode* set to DVI, the picture could randomly drop out.
- **No more flickering lines in DVI mode.** On boards with HSTX video, with *Display Mode* set
  to DVI, now and then a single line was shown shifted to the right for one frame.

# v0.2

## What's new

- **The numeric keypad can type numbers.** Num Lock switches its digits between joystick
  (the default) and digits. Its `/ * - + .` and Enter keys always type. In C128 BASIC and
  CP/M it works as the C128's own numeric keypad.

## Fixes

- **The arrow keys work in CP/M programs such as SuperCalc.** Shift with an arrow key moves
  along the CP/M command line.
- **The readme explains how to switch the C128 to its 80-column screen**, for BASIC and CP/M.
- **Less output on the serial console.** Timing and memory messages are no longer printed
  during play.

# v0.1

First release.

## What works

- **The Commodore 64**, with its graphics and sound, at full speed.
- **Programs** (`.prg`, `.t64`) start straight from the menu.
- **Disk drive 8** with `.d64` and `.g64` images, read and write, including games with their
  own fast loaders. **Fast disk load** (on by default) loads programs at once instead of at
  the speed of a real drive. Disks can be changed and blank disks created from the settings
  menu.
- **Tapes** (`.tap`), including turbo loaders, and saving to tape.
- **Cartridges** (`.crt`), including Ocean, EasyFlash and Magic Desk cartridges.
- **BASIC** without loading anything, through the `C64 BASIC` entry in the menu.
- **The Commodore 128** on boards with HDMI (HSTX) and PSRAM: BASIC 7.0 on the 40- and
  80-column screens, C64 mode, CP/M 3.0 and a 1571 drive with `.d71` disks.
- **USB keyboard** in a US layout (keys type what is printed on them) or the C64's own layout.
- **Two joysticks** from USB gamepads, NES/SNES controllers, Wii controllers or the numeric
  keypad.
- **Serial keyboard**: text sent to the board's serial console is typed into the computer,
  such as a BASIC listing pasted from a PC or CP/M commands.
- **Boards without PSRAM** run the C64 too: the first start copies the ROMs from the SD card
  into the board's flash, which takes a few seconds.
- Builds for all 12 RP2350 board configurations, plus the
  [pico-bootLoader](https://github.com/PicoPlus-devel/pico-bootLoader) variant.

## Limitations

- PAL only; the picture does not show the side borders.
- Tapes load at the speed of a real datasette.
- Not available yet: NTSC machines, the RAM Expansion Unit, save states.

<a name="downloads___"></a>
## Downloads by configuration

Binaries for each configuration are listed below. For board-by-board wiring, PCB designs and
3D-printable cases, refer to the
[pico-infonesPlus documentation](https://github.com/PicoPlus-devel/pico-infonesPlus#setup). The
boards and their pinouts are the same, but pico-c64 runs on RP2350 boards only.

### Standalone boards

| Board | Binary |
|:--|:--|
| Adafruit Metro RP2350 | [picoC64_AdafruitMetroRP2350_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_AdafruitMetroRP2350_arm.uf2) |
| Adafruit Fruit Jam | [picoC64_AdafruitFruitJam_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_AdafruitFruitJam_arm_piousb.uf2) |
| Adafruit Fruit Jam with the Fruit Jam Touch Deck | [picoC64_AdafruitFruitJamTouchDeck_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_AdafruitFruitJamTouchDeck_arm_piousb.uf2) |
| PicoPocket and PicoPocket Royale | [picoC64_PicoPocket_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_PicoPocket_arm.uf2) |
| Adafruit Feather RP2350 + TLV320DAC3100 | [picoC64_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_AdafruitFeatherRP2350_TLV320DAC3100_arm_piousb.uf2) |
| Waveshare RP2350-PiZero | [picoC64_WaveShareRP2350PiZero_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_WaveShareRP2350PiZero_arm_piousb.uf2) |

### Breadboard / Custom PCB

Adafruit DVI Breakout + MicroSD card breakout, or the custom PCB.

| Board | Binary |
|:--|:--|
| Pico 2 / Pimoroni Pico Plus 2 | [picoC64_AdafruitDVISD_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_AdafruitDVISD_pico2_arm.uf2) |

### PCB Waveshare RP2350-Zero (PCB required)

[Binary](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_WaveShareRP2350ZeroWithPCB_arm.uf2)

### PCB Waveshare RP2350-USBA (PCB required)

[Binary](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_WaveShare2350USBA_arm_piousb.uf2)

### Pimoroni Pico DV Demo Base

| Board | Binary |
|:--|:--|
| Pico 2 / Pimoroni Pico Plus 2 | [picoC64_PimoroniDVI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_PimoroniDVI_pico2_arm.uf2) |

### SpotPear HDMI

For more info about the SpotPear HDMI see https://spotpear.com/index/product/detail/id/1207.html and https://spotpear.com/index/study/detail/id/971.html.

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picoC64_SpotpearHDMI_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_SpotpearHDMI_pico2_arm.uf2) |

### Murmulator M1

For more info about the Murmulator see https://murmulator.ru/.

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picoC64_MurmulatorM1_pico2_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_MurmulatorM1_pico2_arm.uf2) |

### Murmulator M2

For more info about the Murmulator see https://murmulator.ru/.

| Board | Binary |
|:--|:--|
| Pico 2 / Pico 2 W | [picoC64_MurmulatorM2_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_MurmulatorM2_arm.uf2) |

### Olimex RP2040-PICO-PC

| Board | Binary |
|:--|:--|
| Pico 2 | [picoC64_OlimexPicoPC_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_OlimexPicoPC_arm.uf2) |

There is no Pico 2 W binary for this board.

### Pico Computer 3

For more info about the Pico Computer 3 see https://github.com/UKTailwind/Pico-Computer-3

| Board | Binary |
|:--|:--|
| Pico Computer 3 (PC3) | [picoC64_PicoComputer3_arm.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_PicoComputer3_arm.uf2) |

### PCB Waveshare RP2350-PiZero

For more info about this PCB, designed by Liu Szuping, see [PCB with Waveshare RP2350-PiZero](https://github.com/PicoPlus-devel/pico-infonesPlus#pcb-with-waveshare-rp2350-pizero). The PCB design is not yet available.

| Board | Binary |
|:--|:--|
| Waveshare RP2350-PiZero (*) | [picoC64_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2](https://github.com/PicoPlus-devel/pico-c64/releases/latest/download/picoC64_WaveShareRP2350PiZeroLiuPCB_arm_piousb.uf2) |

This binary is only for the RP2350-PiZero on this PCB.

(*) If you fitted this board with PSRAM and it has a non-Winbond flash chip, apply the [flash_config fix](https://github.com/PicoPlus-devel/pico-infonesPlus#psram-with-a-non-winbond-flash-chip) before flashing the emulator.
