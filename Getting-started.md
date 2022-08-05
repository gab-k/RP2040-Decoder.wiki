## Overview
In order to make use of this project, you will need the following:
 - The RP2040-Decoder board itself
 - Debugger (e.g. Raspberry Pi Pico or other multi-drop SWD debug interfaces might work as well)

## 1. Where to get the board?
You can of course choose any preferred PCB manufacturer, the PCB is designed to be compliant with JLCPCB.com 2 layer board capabilities (hole diameter/clearence/etc.). Regarding assembly, you can of course assemble the board yourself but I would not recommend it (especially the RP2040 QFN Package is not easy to solder). Alternatively you can order the board fully or partly assembled. All parts are normally available at LCSC.com who supply parts to JLCPCB.com.

## 2. Production files?
In order to generate export the production files (Gerber/BOM/Pick and Place) you need [KiCad](https://www.kicad.org/download/) 6 which is open source.

## 3. Building and flashing
To build the software and run it on the Controller we need to interface the RP2040 using Serial Wire Debug. A detailed guide on how to do this using another RP2040 board (Raspberry Pi Pico) is available here: [Getting started - Pico](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf). Chapter 5 & 6 and Appendix A are the most relevant but you might also refer to chapter 9 if you are using Windows or macOS.

**Alternatively, for windows users, it is recommended to follow the [Quick start guide](https://github.com/gab-k/RP2040-Decoder/wiki/Quick-start-guide-(Windows)).**