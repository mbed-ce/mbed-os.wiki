Mbed CE supports DMA-based SPI on most STM32 device families.  This allows SPI transfers of arbitrary length to occur in the background with no involvement from the main CPU except at the start and end of the transfer.  There are a few things to be aware of though:

- **STM32F4xx and STM32F7xx:** DMA may not be used on both SPI5 and SPI6 at the same time, since these peripherals share their DMA channels.  Either one of SPI5 and SPI6 may be used with DMA so long as the other one is not.
- **STM32H7xx:** DMA may not be used on SPI6, since this SPI is not connected to the main DMA controller.

### DMA Line Mapping

STM32 devices generally fall into three categories with regard to how they map their peripherals to their DMA controller.  The way that this mapping works is an important factor into whether you can use DMA to create the design that you want, especially if you intend to use DMA features in your own applications.

Some devices simply use an "OR" gate to combine several peripherals' DMA request lines together into the request line for each DMA channel.  These devices have no flexibility in their DMA configurations.  For example, if you wanted to use both SPI1 and I2C3 with DMA on STM32F3, since these two peripherals share a single DMA channel, you'd be out of luck.  These "completely fixed" devices include:
- STM32F0
- STM32F1
- STM32F3
- STM32L1

Other devices use a "request selection" model.  On these devices, each DMA channel has several possible request lines it can use, each of which goes to one peripheral.  These devices generally have at least two possible channel+request combinations for each peripheral, so you have more possible configurations for DMA.  However, you can still run into trouble if both possible options for a peripheral are used by other DMA channels...

These "request selection" devices include:
- STM32F4
- STM32F7
- STM32L4

Lastly, yet other devices use a DMA Mux-based architecture.  The DMA mux is a separate input stage to the DMA controller which allows any DMA request source to be routed to any DMA channel.  On these devices, the selection of DMA channels can be done completely arbitrary and basically was just done by Mbed in numeric order.  DMA Mux devices include:
- STM32L4+
- STM32H7
- STM32G0
