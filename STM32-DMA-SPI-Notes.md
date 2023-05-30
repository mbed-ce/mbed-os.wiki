Mbed CE supports DMA-based SPI on most STM32 device families.  This allows SPI transfers of arbitrary length to occur in the background with no involvement from the main CPU except at the start and end of the transfer.  There are a few things to be aware of though:

- **STM32F4xx:** DMA may not be used on both SPI5 and SPI6 at the same time, since these peripherals share their DMA channels.  Either one of SPI5 and SPI6 may be used with DMA so long as the other one is not.
- **STM32H7xx:** DMA may not be used on SPI6, since this SPI is not connected to the main DMA controller.