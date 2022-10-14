## Arduino Nano 33 BLE Overview

The Arduino Nano 33 BLE is a small board from Arduino containing an ARM microcontroller with bluetooth capabilities.  The Arduino Nano 33 BLE uses a U-Blox NINA-B306 module, which itself contains an nRF52840 MCU.  To flash code, Arduino provides a USB bootloader, and Mbed can flash code using this bootloader or an external SWD debugger.  This board is a convenient option for projects which need to use bluetooth in an affordable and small form factor!

![Nano 33 BLE](https://cdn.shopify.com/s/files/1/0506/1689/3647/products/ABX00030_03.front_1200x900.jpg?v=1626445244)

## Feature Overview
| CPU | Flash/Code Memory | RAM | Communication Peripherals | Other Features |
|---|---|---|---|---|
| Cortex-M4F, clocked at up to 64 MHz | **Without Arduino bootloader** <br> Total: 1MiB <br> Available to user:* 987 kiB <br> **With Arduino bootloader:** <br> Total: 960kiB <br> Available to user:* 923kiB | **Total:** 256kiB <br>**Available to user:*** 244kiB | <ul><li>2x I2C/SPI combo</li><li>1x additional SPI</li><li>1x QSPI (currently not supported)</li><li>2x UART</li><li>1x USB</li><li>Bluetooth 5 radio</li></ol> | <ul><li>12-input ADC (AnalogIn)</li><li>4x PWM (must share a common frequency)</li><li>RTC (currently not supported)</li><li>Hardware RNG</li><li>DMA (currently not supported)</li></ol>|

*"Available to user" subtracts both regions of memory unusable by Mbed OS projects and the baseline memory used by a minimal build of Mbed OS.

## Misc MCU Info
### Pin Mapping
Most Mbed boards are limited to using specific peripherals (e.g. I2C, SPI) on specific pins.  However, the Nano 33 BLE and its nRF52840 allow using all peripherals, other than the ADC, on absolutely any pin on the device.  This means you aren't restricted to the pins labeled as SPI and I2C in the pinout!  However, you still must respect the total number of peripherals available, e.g. you can only create a total of 2 UARTs.

There's an additional consideration for SPI and I2C busses: Each I2C instance shares resources with one of the SPIs.  So, if you create two I2Cs, you only can make one SPI, and if you create three SPIs you can't use I2C at all.

## Datasheets
- Arduino Nano 33 BLE pinout: [ABX00030-datasheet.pdf](https://docs.arduino.cc/static/d6179b15aacea06833974a56be3d12cc/ABX00030-datasheet.pdf)