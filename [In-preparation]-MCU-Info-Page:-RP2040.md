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
* Because Raspeberry Pi Pico is board without an on-board debugger then you also need to choose an external debug probe. Currently only Picoprobe is supported
* Choose an upload method according to [MbedCE Upload methods](https://github.com/mbed-ce/mbed-os/wiki/Upload-Methods) in the context of choosed Deploy/Debug method. Also care must be taken about the supported methods for [Raspeberry Pi Pico](https://github.com/mbed-ce/mbed-os/blob/master/targets/upload_method_cfg/RASPBERRY_PI_PICO.cmake). Currently supported just by pyOCD.
* For more use [MbedCE Wiki](https://github.com/mbed-ce/mbed-os/wiki)


## Additional information
* Default STDIO console used for MbedOS crash reports or printf debugging uses macros CONSOLE_TX aka pin mask P0 and CONSOLE_RX aka pin mask P1.
* TODO



### Core Clock
TODO

## Debug probe
 ### Picoprobe (for more just PPD - PicoProbeDebugger)
 PPD is cheapest way to have a debugger for the RP2040, just buy second Raspberry Pi Pico for 4$ and and upload picoprobe.uf2 file (from official site TODO), then connect necessary wires and you have it done.
![Picoprobeconnection](https://www.digikey.com/maker-media/bed6afe4-af01-4a6a-b2d0-d768934f6ab5)
The PPD
TODO


## Alternative upload with .uf2
[elf2uf2](https://github.com/rej696/elf2uf2)

## Known issues
* TODO
