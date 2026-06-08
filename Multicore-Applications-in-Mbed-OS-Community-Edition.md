This document lays out a plan for how Mbed CE will be extended to have (much better) support for multicore microcontrollers.

## Background and Current Status
### Multicore MCUs
Over the last decade, several microcontroller manufacturers have released multicore ARM MCUs. These MCUs integrate two or more CPU cores within a single physical microcontroller. Generally, the cores share the same address space (though there may be some functionality only accessible to one core or the other). On these MCUs, there is generally one "primary" core which starts executing code immediately when the chip comes out of reset. Other cores are "secondary" cores that need to be started by the primary core (by passing them a code address to begin executing). 

Multicore MCUs generally come in two different flavors: Symmetric MultiProcessing (SMP), and Asymmetric MultiProcessing (AMP). In SMP microcontrollers, you have multiple cores which are (near) identical and can execute the same machine instructions. An example would be the RP2040, with its two identical Cortex-M0+ cores. AMP microcontrollers, on the other hand, have multiple cores of different types whose images need to be compiled with different compiler settings. This is common when microcontroller designers add additional smaller cores intended for the main core to delegate smaller tasks to.

### Current Mbed Support

Currently Mbed supports the following multicore MCUs:

- Raspberry Pi RP2040: SMP, 2x Cortex-M0+
- Raspberry Pi RP235X: SMP, 2x Cortex-M33
- NXP MIMXRT1176: AMP, 1x Cortex-M7 + 1x Cortex-M4
- STM32 STM32H745 and H747: AMP, 1x Cortex-M7 + 1x Cortex-M4

On three out of these four, Mbed has no facilities for developing for the secondary CPU at all and exclusively builds code for the primary CPU. On the STM32H745/747, some infrastructure (linker script, build system targets, etc) does exist for developing for the secondary CPU, but it is not hooked in properly with the build system (appears to have been created only for Arduino IDE support). This infrastructure does not work together with Mbed CE's build system features at all and would likely require flashing code to each core separately.

## Multithreading or Multiprocessing?

Generally, there are two different software approaches one can take to multicore support: either having multiple threads running within one application (like a desktop OS), or having multiple, mostly-independent applications running on each core (each with their own code binary and memory space). This is similar to "multiprocessing" on a desktop OS, where you have multiple processes which may communicate but can't directly access each other's memory.

A multithreading-based approach is much more efficient of flash and RAM space, but comes at the cost of more complexity in the OS and in the user application. On the OS side, your Real-Time OS (RTOS) library needs to know how to activate the secondary cores and have them correctly share state with the primary core. And in both the OS and the application, code now needs to account for the fact that multiple cores will be executing multiple functions at the same exact time -- things like cache coherency and reentrancy enter the chat in a way that they don't really otherwise. And of course, multithreading only works with symmetric multiprocessing, where each CPU can execute the same exact code.

Unfortunately, the RTOS used by Mbed, Keil RTX, does not support multithreading, and Mbed OS isn't really set up for it in other ways either. When you add in the fact that the significant majority of multicore MCUs supported by Mbed (in fact, all of them not made by Raspberry Pi) are asymmetric multiprocessors, it doesn't really seem promising for a multithreading-based approach with Mbed. It would be a great deal of work, and only a few targets would benefit from it.

Based on this, I believe it is worth deciding that, at least for the foreseeable future, Mbed will operate in an asymmetric multiprocessing mode only. This means that you will always have _n_ different application images in flash and RAM for _n_ CPU cores, and these applications will largely operate independently of each other except for specific multiprocessing functionality. This comes at a cost of memory efficiency (you'll pay around 20-50k code size and 10ish k of RAM to hold Mbed and the C library for each core you use), but it is the much more feasible alternative for the Mbed CE project at this time.

## Literature Review: How do other projects solve these problems?
### RPi Pico SDK

**Shared Memory:** Raspberry Pi Pico uses a SMP design, where both CPU cores execute out of the same image. This means memory is shared by default. If you want your memory to _not_ be shared, you generally have to declare it on the stack, or just declare different variables for different cores to use.

**Synchronization:** RP2xx MCUs have hardware spinlocks that provide mutex-type functionality.

### Arduino
- Appears to use a high-level wrapper that integrates [rpclib](http://rpclib.net/) (for serializing C++ method calls into binary with msgpack) and [OpenAMP](https://github.com/OpenAMP/open-amp/tree/main) (for implementing a queue between the two cores using shared memory).
- Seems fairly heavy, especially the need to integrate msgpack
### OpenAMP
## Build System Design
### Requirements
- Ability to define cores via target JSON
- Ability to configure allocations to each core for each RAM and flash bank
- Ability to build and flash the application (for both cores!) with one click
- Ability to attach a debugger to either core (TODO is it possible to debug both at the same time?)

### Compile Definitions
- `DEVICE_MULTICORE` - Defined if this CPU has multiple cores
- `MBED_THIS_CORE` - Gives the current CPU core that is being compiled for. 
- `MBED_CORE_xxx` - Gives the core index of the core with the given name. 
  - On RP2040, we would have `MBED_CORE_0=0` and `MBED_CORE_1=1`
  - On STM32H745, we would have `MBED_CORE_CM7=0` and `MBED_CORE_CM4=1`

## Basic Multicore API
### HAL API
- `int hal_secondary_core_start(uint8_t coreIdx, uint32_t vectorTableAddr)`
  - Starts a secondary core (given by `coreIdx`) executing at the given vector table address (usually the beginning of the flash image).
  - Upper layer code ensure that this can only be called if the given core is ready to be started and that this is only called on the primary core
  - Returns error code or 0 on success
- `void hal_secondary_core_kill(uint8_t coreIdx)`
  - Stops the given secondary core, keeping it held in reset until it is started again.
  - Upper layer code ensure that this is only called on the primary core
### Upper Level API
- C++ namespace called `multicore`
  - `multicore::start_secondary(uint8_t coreIdx)` - See secondary_core_start(). Ifdef'd out when not on core 0. If the secondary core is not currently in NOT_STARTED state, this calls kill_secondary() first.
  - `multicore::kill_secondary(uint8_t coreIdx)` - See secondary_core_kill(). Ifdef'd out when not on core 0.
  - `multicore::get_state(uint8_t coreIdx)` - Returns most recent known state of the given core. This is tracked at the software level via shared memory.
    - Possible states:
       - `NOT_STARTED`: Not doing anything, waiting to be started
       - `STARTING`: Enabled via `start_secondary()`. Application has not finished booting yet though.
       - `RUNNING`: Actively executing code.
       - `DONE`: Completed its program and has returned from main().


## Shared Memory and Cache Coherency API

How to do this?
- Have a specific linker script section for things shared between all the cores
    - Would need to have all applications include the exact same set of shared variables to make this work.
    - Depends on the linker deterministically laying out variables in the same order and spacing within this section for each core. Is this guaranteed in any way? Would it work with both LLD and GNU LD? 
- Only actually declare things on the primary core, then do some post-processing of the elf file to generate a symbol name -> address mapping for shared memory data items that tells the primary core what address they are at.
    - I am more sure that this would work but it's more complicated

## Multicore Spinlock API
Our first multicore primitive is a very basic one: a spinlock. This is similar to a mutex in that it can be unlocked or locked, and only one core may hold it at one time. However, spinlocks are basic in that if a core does not hold a spinlock but wants to, it cannot do a blocking wait: it has to keep "spinning" and checking it over and over. This means that spinlocks are often used as simple building blocks for more complex threading primitives that allow such waits.

### Spinlock Peripherals
First, let's examine the spinlock peripherals available on each MCU.

Also note that many MCUs can support a software implementation of spinlocks via LDREX/STREX instructions, but not all cores (e.g. Cortex-M0) support this.

|Target Family|Peripheral used for spinlocks|Number of HW spinlocks|CPU core supports SW spinlocks?|
|---|---|---|---|
|RP2040|SIO|32, but 13 reserved by SDK (might be possible to reduce)|No|
|RP234x|SIO|19 due to errata, 13 reserved by SDK|Yes|
|MIMXRT117x|SEMA4|16|Yes|
|MCX N54|SEMA42|16|Yes|
|STM32H745x/7x|HSEM|32, 6 reserved by SDK|Yes|

Looking at the options on each MCU, it appears that the RP2040 is the biggest limiting factor, as its core does not support SW spinlocks. Meanwhile, the RP2350 has a very small number of available spinlocks, but supports SW spinlocks.

This leads us to the following requirements for the spinlock API:
- Must support HW spinlocks for the case where there are no SW spinlocks
- Should support SW spinlocks if the HW spinlocks are exhausted, giving us the ability to support MCUs like the RP2350 more cleanly
- Every MCU has the ability to check if a spinlock is locked, but not all (RP2xxx) have the ability to see what core is holding the spinlock.

With this strategy, we are guaranteed at least 19 spinlocks for Mbed + the application to use on all supported MCUs.

### HAL API
Note that some MCUs we want to support only have a small number of hardware spinlocks. It's desirable for the application to be able to use more than the number supported by HW. So, we implement an indirection mechanism.

- `MBED_NUM_HW_SPINLOCKS`: Defined to the number of available hardware spinlocks on this platform. This includes the number available both to Mbed OS and to user code. It does not include any spinlocks reserved by the processor SDK, if any. May be set to -1 if an infinite number of spinlocks can be used (pure SW implementation).
- JSON setting `multicore.num-sw-spinlocks`: Defined to the number of software spinlocks which will be made available to each core. Only used on CPU cores with software spinlock support, otherwise is 0.
- `int hal_multicore_spinlock_try_lock(uint32_t lock_number)`
  - Tries to lock the given spinlock. Returns 1 if locked, 0 otherwise.
  - `lock_number` may be any integer between 0 and `MBED_NUM_HW_SPINLOCKS - 1`
  - Locking is not recursive: If the spinlock is already held by the current core, a best-effort attempt will be made to return an indicative return code (2), but a 0 return with no other indication is also possible.
- `void hal_multicore_spinlock_unlock(uint32_t lock_number)`
  - Unlocks a spinlock.
- `void hal_multicore_spinlock_check(uint32_t lock_number)`
  - Check whether the spinlock is locked without trying to lock it.

### C++ API

This API provides access to spinlock functionality. It has a lot of common functionality with `rtos::Mutex` intentionally, so that a `ScopedLock` can be used to lock and release the spinlock.

```cpp
namespace multicore
{
class Spinlock : mbed::NonCopyable {
public:
    /// Construct a Spinlock instance.
    /// Must pass the lock number. A software lock will be used if this is greater than or equal to MBED_NUM_HW_SPINLOCKS.
    /// If the lock number is greater than the number of available HW and SW spinlocks, this will assert fail.
    /// Multiple Spinlock class instances may be constructed for the same lock number (on any core); they will all refer to the same underlying lock.
    Spinlock(uint32_t lock_number);

    /// Check whether the spinlock is locked without trying to lock it.
    bool is_locked() const;

    /// Locks the spinlock, holding the CPU in a busy loop until it can be locked.
    /// Also enters a critical section to remove that chance that an ISR will execute while holding the spinlock.
    /// Locking is not recursive: If the spinlock is already held by the current core, a best-effort attempt will be made to assert fail,
    /// but a deadlock is also possible.
    void lock();

    // Remainder of API same as rtos::Mutex
    bool trylock();
    bool trylock_for(Kernel::Clock::duration_u32 rel_time);
    bool trylock_until(Kernel::Clock::time_point abs_time);
    void unlock();
};
}
```

To implement software spinlocks, an array of boolean flags will be declared in shared memory (with its size based on `multicore.num-sw-spinlocks`).

## Multicore Event API
### Notification Peripherals
|Target Family|Peripheral|Description|Notes|
|---|---|---|---|
|RP2xxx|SIO FIFO|8-entry (RP2040) / 4-entry (RP235x) FIFO for each core, each entry is a uint32.|Used by SDK to implement starting core 1 from core 0|
|MCX N54|MAILBOX|32-bit register, where any bit being set generates an interrupt in the selected core|The datasheet implies that this is only usable by cortex M33 0, but looking at NXP example code it seems that "CPU 1" in the docs also applies to the second M33|
|MIMXRT117x|MU|4x 32-bit registers in each direction, where a write to any of the registers (with any value) sets a flag on the other core that can trigger an interrupt. When the corresponding register is read, an "empty" bit is cleared for the transmitter (which can also trigger an interrupt)|
|STM32H745x/7x|HSEM|32x semaphores (same peripheral as above) with support for getting an interrupt when one or more chosen semaphores become free.|


## Queuing API
## Standard Output
## Procedure Calls