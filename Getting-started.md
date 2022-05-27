## Overview
In order to make use of this project, you will need the following:
 - The RP2040-Decoder board itself
 - Debugger (e.g. Raspberry Pi Pico any other SWD Debug Interface might work as well)

## 1. Where to get the board?
You can of course your preferred PCB manufacturer, the PCB is designed to be compliant with JLCPCB.com 2 layer board capabilities (hole diameter/clearence/etc.). Regarding assembly, you can of course assemble the board yourself but I would not recommend it (especially the RP2040 QFN Package is not easy to either reflow solder or even hand solder). The probably better alternative is to get the board fully assembled. All parts are normally available at LCSC.com who supply parts to JLCPCB.com. Of course you can choose any other PCBA service and I am in no way affiliated with LCSC or JLCPCB. The reason I am listing this particular service is because they are the most affordable.

## 2. Production files?
In order to export the production files you need KiCad 6 which is open source. Everything you need is included in the /KiCad directory and can be exported using KiCad.

## 3. Debugging and programming Flash
To get the software up and running we need to interface the RP2040 using Serial Wire Debug. A detailed guide on how to do this using another RP2040 board (Raspberry pi pico / picoprobe) is available here: [Getting started - Pico](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf)

Chapter 5 and Appendix A are the most relevant but you might also refer to chapter 9 if you are using Windows or macOS.