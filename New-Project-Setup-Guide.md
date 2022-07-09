This page will walk you through the process of setting up a totally blank project that uses Mbed OS.  Note that this already assumes you have the development environment set up, including ARM GCC, CMake, and Ninja (instructions todo).

1. Create empty Git repo: `git init`
2. Add Mbed OS as a submodule: `git submodule add --depth 1 https://github.com/mbed-ce/mbed-os.git mbed-os`
3. Make sure that only the most recent commit of Mbed OS is cloned: `git config -f .gitmodules submodule.mbed-os.shallow true`
4. Create a basic mbed_app.json:
```json
{
    "target_overrides": {
        "*": {
            "platform.stdio-baud-rate": 115200,
            "platform.stdio-buffered-serial": 1
        }
    }
}
```
5. Make sure you have the needed Python requirements: `python -m pip install -r mbed-os/tools/requirements.txt`
6. Configure Mbed OS for your board target (replace `<TARGET>` with your target): `mbedtools configure -t GCC_ARM -m <TARGET> --mbed-os-path mbed-os --output-dir .`
Note: You will need to rerun this command if you change targets or change anything in mbed_app.json.
7. Create a basic CMakeLists.txt:
```cmake
cmake_minimum_required(VERSION 3.19)
cmake_policy(VERSION 3.19)

# Initialize Mbed OS build system. 
# Note: This block must be before the project() call.
set(MBED_CONFIG_PATH ${CMAKE_CURRENT_SOURCE_DIR}) # Directory where mbed_config.cmake is located
include(mbed-os/tools/cmake/app.cmake)
add_subdirectory(mbed-os)

project(MyMbedApp)
```
8. Create a build directory: `mkdir cmake-build-develop && cd cmake-build-develop`
9. Run CMake: `cmake -GNinja -DCMAKE_BUILD_TYPE=Develop ..`
10. Create an empty program, MyProgram.cpp:
```cpp
#include "mbed.h"

int main()
{


	while(true) {}

	// main() is expected to loop forever.
	// If main() actually returns the processor will crash
	return 0;
}
```
11. Build your program by adding this to your CMakeLists:
```cmake
add_executable(MyProgram MyProgram.cpp)
target_link_libraries(MyProgram mbed-os) # Can also link to mbed-baremetal here
mbed_set_post_build(MyProgram)
```
Note: Unlike Mbed OS 6, Mbed CE lets you create multiple executables, as well as STATIC and OBJECT libraries, in one CMake project.

12. Build your program by running `ninja MyProgram` in the build directory
13. Flash your program to the device by running `ninja flash-MyProgram` in the build directory.

