# MCU [RP2040]() feature overview
| CPU | Flash/Code Memory | RAM | Communication Peripherals | Other Features |
|---|---|---|---|---|
| 133 MHz dual Cortex-M0+ | 2 MB Flash memory<br> (ext. on-board chip)| 264 KB SRAM <br> (in six independent banks)| <ul><li>2x I2C</li><li>2x USART/UART</li><li>2x SPI</li><li>1x USB</li></ol> | <ul><li>ADC 3x 12bit (AnalogIn)</li><li>PWM</li><li>RTC</li><li>GPIO with external interrupt capability</li></ol>|
### Datasheets
- Electrical Datasheet: [RP2040](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)
- For more manuals or notes [visit raspberrypi.com page](https://www.raspberrypi.com/products/raspberry-pi-pico/)

## Boards based on this MCU:
* [Raspeberry Pi Pico]()


# Raspeberry Pi Pico overview (Pico)
> NOTE: TODO

For more we will use just **PCIO**, and also as a TARGET name **RASPBERRY_PI_PICO**.
TODO

**Board features**
* Small foot-print
* TODO

**Board limitations**
* TODO


## Getting started with Raspeberry Pi Pico under MbedCE
* Choose and setup environment and new project according to [MbedCE guides](https://github.com/mbed-ce/mbed-os/wiki).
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


## Dragc&drop with.uf2
If you want to upload binary via dragc&drop then you need an app called [elf2uf2](https://github.com/rej696/elf2uf2) after clone and build the app just use this command in console `elf2uf2 C:\WORK_SPACE\PROJECT_NAME\build\main.elf C:\WORK_SPACE\PROJECT_NAME\build\main.uf2, this gnare the .uf2 file that you can upload via drag&drop.

## Known issues
* TODO
