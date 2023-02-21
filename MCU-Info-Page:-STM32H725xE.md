# MCU [STM32H725xE](https://github.com/mbed-ce/mbed-os/tree/master/targets/TARGET_STM/TARGET_STM32H7/TARGET_STM32H725xE) feature overview
| CPU | Flash/Code Memory | RAM | Communication Peripherals | Other Features |
|---|---|---|---|---|
| Cortex-M7FD, clocked at up to 550 MHz | 512 Kbytes<br>| up to 564 Kbytes| <ul><li>5x I2C</li><li>5x USART/UART</li><li>1x LPUART</li><li>6x SPI</li><li>2x FDCAN (Just CAN is supported)</li><li>1x USB OTG FS</li><li>1x Ethernet</li></ol> | <ul><li>ADC - 2x 16bit, 1x 12bit (AnalogIn)</li><li>DAC - 2x 12bit (AnalogOut)</li><li>PWM</li><li>RTC</li><li>Hardware CRC Engine</li><li>DMA (currently not supported)</li><li>Up to 24 Timers</li><li>GPIO with external interrupt capability</li></ol>|
### Datasheets
- Electrical Datasheet: [DS11912](https://www.st.com/resource/en/datasheet/stm32h725ae.pdf)
- For more manuals or notes [visit ST page](https://www.st.com/en/microcontrollers-microprocessors/stm32h725ae.html#documentation)

## Boards based on this MCU:
* [Wio Lite AI (Wio-H725AE)](https://github.com/mbed-ce/mbed-os/wiki/MCU-Info-Page:-STM32H725xE#wio-lite-ai-overview-wio-h725ae)


# Wio Lite AI overview (Wio-H725AE)
![WIO_H725AE_pinout](https://user-images.githubusercontent.com/23274499/219501057-e70fcc17-9631-4ea0-b167-1f478038ee88.png)
> NOTE: The on-board labels of pins for UART3 are described in reverse. In the schematics are all labels of used UARTS in reverse, it seems intentional.


For more we will use just **Wio-H725AE**, and also as a TARGET name **WIO_H725AE**.
The Wio-H725AE [board was developed by Seed Studio](https://www.seeedstudio.com/Wio-Lite-AI-Single-Board-p-5120.html) and is focused on an AI. I know nothing about AI, but we can take advantage of this board for logging from sensors or together with a [display](https://www.seeedstudio.com/Wio-Lite-AI-p-5119.html) and also its wireless connectivity.

**Board features**
* Small foot-print
* Flexible board power supply: USB VBUS or external source (3.3V, 5V)
* on-board HSE 25 MHz crystal as system clock source
* Programming/Debug port (SWD) on the header
* USB-C connector connected to on-chip USB OTG
* MicroSD card slot on board's back side
* On-board 8MB APMemory PSRAM
* On-board 16MB SPI Nor flash
* Display connector - 40 Pin FPC port for LCD RGB565 or RGB888
* Camera connector - 24 Pin FPC port for DCMI Camera（OV2640）
* Audio Connector - 12 Pin FPC port for Audio
* Wireless connectivity - RTL8720 (Seeed) Dual-band 2.4GHz / 5GHz Wi-Fi Bluetooth
* User LEDs: LED1 (orange), LED2 (red)
* Push buttons: RESET and a User button: BUTTON1

**Board limitations**
* Because most pins was dedicated to connectors for Display, Camera and Audio, then there is just few pins remaining for standart usage. It is probably possible to make a mother board for flex wires of those connectors but...
* The board do not have direct access to the MCU_BOOT0 pin and the only option is bring 3v3 to TP6 (on-board test point which is marked on picture above - small red text on back side).
* On-board SC card slot is connected via MMC instead SPI so it is not usable with Mbed SDBlockDevice API.
* Just one I2C (I2C4) is accessible on the pin header, unfortunately same I2C is used in 24 pin connector for camera.


## Getting started with Wio-H725AE under MbedCE
* Choose and setup environment and new project according to [MbedCE guides](https://github.com/mbed-ce/mbed-os/wiki).
* Because Wio-H725AE is board without an on-board debugger then you also need to choose an external debug probe, for example ST-link - [STM32-Deploy&Debug](https://github.com/mbed-ce/mbed-os/wiki/STM32-Deploy&Debug)
* Choose an upload method according to [MbedCE Upload methods](https://github.com/mbed-ce/mbed-os/wiki/Upload-Methods) in the context of choosed Deploy/Debug method. Also care must be taken about the supported methods for [Wio-H725AE](https://github.com/mbed-ce/mbed-os/blob/master/targets/upload_method_cfg/WIO_H725AE.cmake)
* For more use [MbedCE Wiki](https://github.com/mbed-ce/mbed-os/wiki)


## Additional information
* Default STDIO console used for MbedOS crash reports or printf debugging uses macros CONSOLE_TX aka pin mask PD_8 and CONSOLE_RX aka pin mask PD_9.
* SWO is accessible on the pin PB_3.
* [Wio Lite AI_v1.0_SCH_Final_210715.pdf](https://github.com/mbed-ce/mbed-os/files/10761434/Wio.Lite.AI_v1.0_SCH_Final_210715.pdf)



### Core Clock

| Option Name | Description |
|---|---|
|`USE_PLL_HSE_EXTC`| This option is not enabled by default because pin PH_0 is not accessible on any pin on this board.
|`USE_PLL_HSE_XTAL`| 25MHz HSE crystal on OSC_IN and OSC_OUT.
|`USE_PLL_HSI`|This option uses the internal 16MHz (+-2%) HSI oscillator to generate clock.  This is accurate enough for a lot of applications and does not require any external components at all.|

* All of options above result in 550MHz with enabled USB (default settings).
* Default configuration of Clock source is `USE_PLL_HSI | USE_PLL_HSE_XTAL`, that means when HSE failed for some reason the HSI will be used automatically.


## Known issues
* [Issue #53 - STMicro devices do not pass USB endpoint halt test](https://github.com/mbed-ce/mbed-os/issues/53#issuecomment-1428630109)
* [Issue #131 - Greentea - mbed-hal-sleep-manager test is failing on STM32H7](https://github.com/mbed-ce/mbed-os/issues/131)

## TODO (plans for the future)
* Examples with camera and display.
* Implement the on-board memories 16MB Flash and 8MB RAM.
* Implement Wireless connectivity (Bluetooth/Wifi) with example.
* Implement SDMMC