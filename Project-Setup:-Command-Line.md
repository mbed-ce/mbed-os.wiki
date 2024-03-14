This page will show you how to take an existing Mbed CE project, build it, and debug it using command line tools.

## Building
1. Open a terminal in the project directory.
2. Make sure you have the needed Python requirements: `python3 -m pip install -r mbed-os/tools/requirements.txt` (use python instead of python3 on Windows)
   - On recent Debian/Ubuntu versions, pip can no longer install packages to the system interpreter.  On these systems, you should use `xargs sudo apt-get install -y < mbed-os/tools/requirements.apt.txt` to install the needed python packages via apt instead.
   - This is no longer needed with mbed-os from 3-14-2024 or later
3. Create and enter a build directory: `mkdir build && cd build`
4. Run CMake: `cmake .. -GNinja -DCMAKE_BUILD_TYPE=Develop -DMBED_TARGET=<your mbed target>`
    - Valid options for the MBED_TARGET option are any supported Mbed OS board target, such as `LPC1768` or `NUCLEO_F429ZI`
    - The Develop build type is recommended for normal development work, but there is also the Debug build type which disables optimizations, and the Release build type which disables debug information.
5. Build the project by running `ninja`
6. If the project has an executable which can be flashed, run `ninja flash-<executable>` to upload it to a connected device.

## Debugging

Suppose you want to debug an executable by the name of MyProgram.  

1. First, if you haven't already, you will need to make sure the project is configured to use an upload method that supports debugging.  Read about upload methods on the [Upload Methods page](https://github.com/mbed-ce/mbed-os/wiki/Upload-Methods), and select a method to use using the `-DUPLOAD_METHOD=<method>` flag to CMake. 
2. Now, plug in your target and start a GDB server for it by running `ninja gdbserver` in the build directory.
3. Finally, open another terminal in the build directory and run `ninja debug-MyProgram`.  You should be dropped into a GDB session connected to your target!