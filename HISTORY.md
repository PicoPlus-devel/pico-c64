# History of changes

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
