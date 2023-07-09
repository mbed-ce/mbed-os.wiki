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

Now, put your Pico into bootloader mode using the procedure above and run `picotool info` in a terminal window.  You should see your device show up!  This indicates it's ready to be programmed by Mbed.

**For Windows only:** If your device is not showing up, you might need to manually load the WinUSB driver for it.  This can be done using [Zadig](https://zadig.akeo.ie/).

![Zadig screenshot](https://i.ibb.co/QH6hpR1/zadig-rp2boot-winusb.png)

* Choose and setup environment and a new project according to [MbedCE guides](https://github.com/mbed-ce/mbed-os/wiki).
* Because Raspeberry Pi Pico is board without an on-board debugger then you also need to choose an external [debug-probe](https://github.com/mbed-ce/mbed-os/wiki/%5BIn-preparation%5D-MCU-Info-Page:-RP2040#debug-probe)
* Choose an upload method according to [MbedCE Upload methods](https://github.com/mbed-ce/mbed-os/wiki/Upload-Methods) in the context of choosed Deploy/Debug method. Also care must be taken about the supported methods for [Raspeberry Pi Pico](https://github.com/mbed-ce/mbed-os/blob/master/targets/upload_method_cfg/RASPBERRY_PI_PICO.cmake). Currently supported just by pyOCD.
* For more use [MbedCE Wiki](https://github.com/mbed-ce/mbed-os/wiki)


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
