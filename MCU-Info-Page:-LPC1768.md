# LPC1768 MCU Overview

![LPC1768 board](https://os.mbed.com/media/cache/platforms/LPC1768.jpg.250x250_q85.jpg)

The LPC1768 was the very first MCU to receive support from Mbed back in 2009, and it's one of the only early MCUs that's still supported in the latest Mbed version.  While it might be getting a little long in the tooth, with fairly high power consumption and small RAM compared to its modern competitors, it's still a capable chip with a large array of peripherals.  Not to mention, it has a significant base of educational users who rely on the Mbed LPC1768 dev board for their courses and projects.  Here's hoping we can keep this venerable chip supported for a long time coming!

_Note: Confusingly, the LPC1768 MCU's dev board is also called the LPC1768.  This seems to be an early naming standard that was later dropped.  On this page I'll say "the dev board" when I specifically mean the LPC1768 PCB; otherwise I mean the microcontroller itself._  

## Feature Overview
| CPU | Flash/Code Memory | RAM | Communication Peripherals | Other Features |
|---|---|---|---|---|
| Cortex-M3, up to 100MHz<br>(clocked at 96MHz on the dev board) | **Total:** 512 kiB<br>**Available to user:*** 481.5 kiB | **Total:** 32 kiB (SRAM) + 16 kiB (AHBSRAM0) + 16 kiB (AHBSRAM1)<br>**Available to user:*** 19.1kiB<br>_See note about memory banks below_ | <ul><li>3x I2C (2 pinned out on dev board)</li><li>4x UART (3 pinned out on dev board), one has hardware flow control</li><li>2x SPI</li><li>1x CAN</li><li>1x USB</li><li>1x Ethernet</li></ol> | <ul><li>1x DAC (AnalogOut)</li><li>1x ADC (AnalogIn), 200kHz, 8 multiplexed inputs</li><li>6x PWM outputs (must share a common pulse period)</li><li>RTC</li><li>4x 32-bit hardware timers</li><li>DMA (not supported by Mbed, but can be used through the [MODDMA](https://os.mbed.com/users/AjK/code/MODDMA/) library)</li></ol>|

*"Available to user" subtracts both regions of memory unusable by default Mbed OS projects and the baseline memory used by a minimal build of Mbed OS.

#### A note about LPC1768 memory banks
The LPC1768 divides its RAM into three banks: main SRAM, AHBSRAM0, and AHBSRAM1.  The AHBSRAM banks are optimized for use with DMA, but are also usable as standard RAM.  However, they are not contiguous with the first one, so the GNU linker is not able to automatically place items in these memory banks.  Thus, only the first 32k bank is available to naive code.

To make use of these memory banks, you need to manually place items in them using an attribute declaration.  If you have code like this:
```cpp
SomeLargeObject obj;
```
change it to:
```cpp
SomeLargeObject obj __attribute__((section("AHBSRAM0")));
```
This will move the object into the ABHSRAM0 bank.  This can be used on both global variables and static variables inside functions.

Additionally, when Ethernet connectivity is used, Mbed automatically places the networking buffers into AHBSRAM1.

## Dev Board Firmware Update (PLEASE READ)
As of 2022, new LPC1768 dev boards are still being shipped with very old firmware on their interface chips.  Not only does this firmware not support debugging, it also **makes thread sleeps run for an incorrect amount of time!**  You will find that your MCU sleeps for 10ms when you tell it to sleep for 1ms!  No, I don't know _why_ this happens, but I do know how to fix it.

To update the firmware, simply download [this file](https://os.mbed.com/media/uploads/samux/mbedmicrontroller_141212.if) and save it onto the LPC1768 dev board's USB drive.  Then, unplug the USB connection to turn off the power and plug it back in again.  Leave the board alone for a few seconds, and it should flash the firmware and boot like normal.

More details on the interface firmware [here](https://os.mbed.com/handbook/Firmware-LPC1768-LPC11U24).

## Configuring Clocking
Mbed OS currently uses a fixed clocking configuration for the LPC1768.  A 12Mhz input clock is required, either by connecting a crystal between XTAL1 and XTAL2, or by connecting an external 1.8V oscillator to XTAL1. See the electrical datasheet section 15.2 for details.

Additionally, a 32.768kHz crystal can be connected to the RTCX1 and RTCX2 pins to provide a clock source to the RTC.  However, this is optional, and the crystal is not even powered up until the RTC is used in code.

## Semihosting and the LocalFileSystem
Thanks to being the original Mbed design, this board has a unique feature that is no longer found on any other Mbed targets: the LocalFileSystem.

## Other Notes
### TIM3 Usage
One of the 32-bit timers, TIM3, is used to implement the Mbed us_ticker.  The other three timers are available for application usage.

### Interrupts
The LPC1768 can make use of interrupts (InterruptIn) on any of the port 0 or port 2 I/O pins (on the dev board, that's every pin except p19 and p20).  However, each port shares a single interrupt for all its pins, so performance might not be great if you have a lot of different interrupts firing on different pins (the interrupt handler has to read the interrupt registers to figure out which pin(s) triggered the interrupt).

There are also four external interrupt (EINT0-3) pins which have dedicated interrupts, but these are not supported natively by Mbed.  Note also that the EINT3 interrupt number is shared with regular GPIO interrupts, so only EINT0-2 are usable as dedicated interrupts.

## Datasheets
- [Mbed LPC1768 dev board schematic](http://mbed.org/media/uploads/chris/mbed-005.1.pdf) (note, this is an HTTP download, so you may have to copy the URL to a new tab to get it to download)
- [Electrical Datasheet](https://www.nxp.com/docs/en/data-sheet/LPC1769_68_67_66_65_64_63.pdf)
- [Programmer's Reference Manual](https://www.nxp.com/webapp/Download?colCode=UM10360) (behind registration wall, but free)
