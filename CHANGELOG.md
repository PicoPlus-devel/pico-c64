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

- Includes the changes of v0.3_bl (see [HISTORY.md](https://github.com/PicoPlus-devel/pico-c64/blob/main/HISTORY.md)), which so far were only in pico-bootLoader's SD-card archive.
- The settings menu now marks SAVE with an asterisk when *Joystick port*, *Fast disk load*, *Keyboard layout* or *Machine* is changed, as it does for the other settings.

# previous changes

See [HISTORY.md](https://github.com/PicoPlus-devel/pico-c64/blob/main/HISTORY.md)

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
