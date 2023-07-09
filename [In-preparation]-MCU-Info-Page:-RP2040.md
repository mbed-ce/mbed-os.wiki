# MCU [RP2040]() feature overview
| CPU | Flash/Code Memory | RAM | Communication Peripherals | Other Features |
|---|---|---|---|---|
| 133 MHz dual Cortex-M0+ | 2 MB Flash memory<br> (ext. on-board chip)| 264 KB SRAM <br> (in six independent banks)| <ul><li>2x I2C</li><li>2x USART/UART</li><li>2x SPI</li><li>1x USB</li></ol> | <ul><li>ADC 3x 12bit (AnalogIn)</li><li>PWM</li><li>RTC</li><li>GPIO with external interrupt capability</li></ol>|
### Datasheets
- Electrical Datasheet: [RP2040](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
- For more manuals or notes [visit raspberrypi.com page](https://www.raspberrypi.com/products/raspberry-pi-pico/)

## Boards based on this MCU:
* [Raspberry Pi Pico and Pico W](https://www.raspberrypi.com/products/raspberry-pi-pico/)
* [SparkFun Thing Plus - RP2040](https://www.sparkfun.com/products/17745)

# Raspeberry Pi Pico overview (Pico)
> NOTE: TODO


**Board features**
* Small foot-print
* TODO

**Board limitations**
* TODO


## Getting started with Raspeberry Pi Pico under MbedCE
If you're using a Raspberry Pi Pico with Mbed, you have two options for how to program it. 

### Programming with the Bootloader
The first option is to load files to the board directly using its bootloader.  This requires no extra hardware, but requires a manual procedure (hold down BOOT or BOOTSEL, then plug in the USB) each time you wish to program the board.  

Before the bootloader can be used, the `picotool` loader program must be installed.  On Windows, you may download a binary for the tool [here](https://sourceforge.net/projects/rpi-pico-utils/files/v1.3.0/picotool.exe/download) and copy it into any location on your PATH.  For other platforms, install instructions can be found on the [picotool repository](https://github.com/raspberrypi/picotool).

Now, put your Pico into bootloader mode using the procedure above and run `picotool info` in a terminal window.  You should see your device show up!  This indicates it's ready to be programmed by Mbed.  Use "RASPBERRY_PI_PICO" for MBED_TARGET, which tells Mbed to use the USB port as a serial portby default.

**For Windows only:** If your device is not showing up, you might need to manually load the WinUSB driver for it.  This can be done using [Zadig](https://zadig.akeo.ie/).

![Zadig screenshot](https://i.ibb.co/QH6hpR1/zadig-rp2boot-winusb.png)

### Programming with an SWD Debugger

If you plan to use your Pico for more advanced development, it might be worthwhile to hook up an SWD debugger.  This allows you to program it automatically instead of going through the dance above.  Mbed supports any debugger which exposes the CMSIS-DAP interface, including the highly affordable [Raspberry Pi Picoprobe](https://www.raspberrypi.com/products/debug-probe/) and the [Makerdiary Pitaya-Link](https://makerdiary.com/products/pitaya-link).  To hook up the probe, you must:
- Connect the probe ground to your target ground
- Connect the SWDIO and SWCLK signals between the probe and the target
- Connect the probe's UART signals (TX and RX) to the target.  (Careful! On the Pitaya-Link, the signal labeled "TX" is actually the receive line and should be connected to your board's TX pin).

Use "RASPBERRY_PI_PICO_SWD" for MBED_TARGET, which activates SWD debug support and activates the serial console on the TX and RX pins.  It is recommended to use "OPENOCD" for your UPLOAD_METHOD, though PYOCD may also work.  Once Mbed CE is configured and your probe is hooked up, you should be able to flash code using Mbed CE like normal!

## Additional information
* Default STDIO console used for MbedOS crash reports or printf debugging uses macros CONSOLE_TX aka pin mask P0 and CONSOLE_RX aka pin mask P1.
* TODO



### Core Clock
TODO

## Debug probe
### Picoprobe (for more just PPD - PicoProbeDebugger)
 PPD is cheapest way how to get a debugger for the RP2040, just buy second Raspberry Pi Pico for 4$ and and upload [picoprobe.uf2 from official web page](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#debugging-using-another-raspberry-pi-pico), then connect necessary wires [according to page 61 of getting-started-with-pico](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf) and you have it done.
> If you want to use USB to UART bridge functionality of the PPD, then keep in mind you need a Serial monitor with handling of DTR signal. Also when you want use it during debugging then you need disconnect the COM port before debug session start and connect back after session is started.

### Alternatives 
* Raspberry Pi Debug Probe, same probe just plug & play, however with additional cost.
* If you want spend more money the [pitaya-link](https://makerdiary.com/products/pitaya-link) could be good choice
