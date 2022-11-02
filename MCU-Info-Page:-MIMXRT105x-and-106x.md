# MIMXRT105x/106x Overview
This info page will cover NXP's MIMXRT105x and MIMXRT106x family of MCUs.  These MCUs boast some of the highest clock rates of any Mbed-compatible processor on the market, as well as a huge array of capable peripherals.  So, as long as you can handle their PCB requirements (power supply sequencing, external flash, large BGA package, etc) they're a very compelling option for your large and high-speed projects!

![MIMXRT1050 EVK Picture](https://www.nxp.com/assets/images/en/dev-board-image/IMX_RT1050-EVKB_TOP-LR.jpg)

## Feature Overview
| CPU | Flash/Code Memory | RAM | Communication Peripherals | Other Features |
|---|---|---|---|---|
| Cortex-M7, clocked at up to 600 MHz | **Total:** 4MiB <br> **Available to user:*** 3.94MiB | **Total:** 30MiB <br>**Available to user:*** 29.98MiB | <ul><li>4x I2C</li><li>4x SPI</li><li>1x Ethernet (2x in 106x)</li><li>8x UART</li><li>2x USB</li><li>2x CAN (3x in 106x)</li><li>1x EMMC (currently not supported)</li></ol> | <ul><li>2x 16-input ADC (AnalogIn)</li><li>4x 4-output PWMs (all outputs of each PWM must share a frequency)</li><li>Hardware RNG</li><li>DMA (currently not supported)</li><li>Watchdog</li></ol>|

*"Available to user" subtracts both regions of memory unusable by Mbed OS projects and the baseline memory used by a minimal build of Mbed OS.


## Differences between the models
NXP has created a fairly large family of MCUs with these chips, with only some small differences between them.  Unfortunately, their docs aren't super good at explaining this.  Here's a comparison table I've put together:

| Model | On-Chip Memory | Ethernet Count | XIP Flash Interface <br>(FlexSPI) Count | CAN | LCD Controller, GPU, <br>and Camera Interface | Timer Peripherals |
|---|---|---|---|---|---|---|
| MIMXRT1051 | 512MiB RAM | 1 | 1 | 2x Regular | No | 2x GPT, 1x PIT |
| MIMXRT1052 | 512MiB RAM | 1 | 1 | 2x Regular | Yes | 2x GPT, 1x PIT |
| MIMXRT1061 | 1MiB RAM | 2 | 2 | 2x Regular + 1x CAN FD | No | 2x GPT, 1x PIT, 4x Qtimer |
| MIMXRT1062 | 1MiB RAM | 2 | 2 | 2x Regular + 1x CAN FD | Yes | 2x GPT, 1x PIT, 4x Qtimer |
| MIMXRT1064 | 1MiB RAM + 4MiB Flash | 2 | 2 | 2x Regular + 1x CAN FD | Yes | 2x GPT, 1x PIT, 4x Qtimer |

Basically, the MIMXRT1051 is the base model, and code compatible with it will run on any of the other chips.  The other part numbers simply add features on top of that.

Note: There are also three different grades of these MCUs: 10xxD for consumer products, 10xxC for industrial products, and 10xxX for extended industrial applications.  The D grade allows the full 600MHz frequency but has a limited temperature range.  The C grade down-clocks to 528MHz but has a wider temperature range.  Similarly, the X grade down-clocks to 500MHz but has an even wider temperature range.

## Memory Layout


## Datasheets
- MIMXRT1051/52 Datasheet: [IMXRT1050CEC.pdf](https://www.nxp.com/docs/en/data-sheet/IMXRT1050CEC.pdf)
- MIMXRT1061/1062 Datasheet: [IMXRT1060XCEC.pdf](https://www.nxp.com/docs/en/data-sheet/IMXRT1060XCEC.pdf)
- MIMXRT1064 Datasheet: [IMXRT1064CEC.pdf](https://www.nxp.com/docs/en/data-sheet/IMXRT1064CEC.pdf)
- MIMXRT105x Programmmer's Reference Manual: [MIMXRT1050RM.pdf](https://www.nxp.com/webapp/Download?colCode=IMXRT1050RM) (registration required)
- MIMXRT1050-EVKB User Guide: [MIMXRT1050EVKBHUG.pdf](https://www.nxp.com/webapp/Download?colCode=MIMXRT1050EVKBHUG) (registration required)
- MIMXRT1050-EVKB Design Files Rev B1 [RT1050EVKB-DESIGNFILES-B1.zip](https://www.nxp.com/webapp/Download?colCode=RT1050EVKB-DESIGNFILES-B1&appType=license)
- MIMXRT1050-EVKB Schematic Rev A1 [SPF-30168_A1.pdf](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/mcuxpresso-ide/8031/1/SPF-30168_A1.pdf)