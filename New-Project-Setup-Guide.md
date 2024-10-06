This page will walk you through the process of setting up a totally blank project that uses Mbed CE.  Note that this already assumes you have the [development environment set up](https://github.com/mbed-ce/mbed-os/wiki/Toolchain-Setup-Guide).

Note that as an alternative to this process, you may clone and modify the [hello world project](https://github.com/mbed-ce/mbed-ce-hello-world) as well!

1. In your project folder, create an empty Git repo: `git init`
2. Optional: Add in a [basic gitignore file](https://github.com/mbed-ce/mbed-ce-hello-world/blob/master/.gitignore)
3. Add Mbed OS as a submodule: `git submodule add --depth 1 https://github.com/mbed-ce/mbed-os.git mbed-os`
4. Make sure that only the most recent commit of Mbed OS is cloned: `git config -f .gitmodules submodule.mbed-os.shallow true`. This step is optional for contributors and can be reverted by [this ](https://github.com/mbed-ce/mbed-os/wiki/New-Project-Setup-Guide#note-converting-the-mbed-os-submodule).
5. Create a file called `mbed_app.json5` in the project root directory with the following content:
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
This file is used to configure various Mbed settings for your application.

6. Create a basic CMakeLists.txt:
```cmake
cmake_minimum_required(VERSION 3.19)
cmake_policy(VERSION 3.19)

# Initialize Mbed OS build system. 
# Note: This block must be before the include of app.cmake
set(MBED_APP_JSON_PATH mbed_app.json5)

# If you have a custom target, add its subdirectories and upload method configs here.

include(mbed-os/tools/cmake/app.cmake)
add_subdirectory(mbed-os)

project(MyMbedApp)

# add subdirectories and build targets here

mbed_finalize_build()
```
7. Create an empty program, MyProgram.cpp:
```cpp
#include "mbed.h"

int main()
{
	while(true) {}

	// main() is expected to loop forever.
	// If main() actually returns the processor will halt
	return 0;
}
```
8. Create build rules for your program by adding this to your CMakeLists just before the end:
```cmake
add_executable(MyProgram MyProgram.cpp)
target_link_libraries(MyProgram mbed-os) # Can also link to mbed-baremetal here
mbed_set_post_build(MyProgram)
```
Note: Unlike Mbed OS 6, Mbed CE lets you create multiple executables, as well as STATIC and OBJECT libraries, in one CMake project.

However, if you create library targets, make sure to link them to `mbed-core-flags`, not `mbed-os`.

9. Now, you are ready to set up the CMake project for editing.  We have three ways to do this:
    - On the [command line](https://github.com/mbed-ce/mbed-os/wiki/Project-Setup:-Command-Line)
    - Using the [CLion IDE](https://github.com/mbed-ce/mbed-os/wiki/Project-Setup:-CLion)
    - Using the [VS Code IDE](https://github.com/mbed-ce/mbed-os/wiki/Project-Setup:-VS-Code)

### Note: Converting the Mbed OS Submodule
These instructions cause the Mbed OS submodule to be cloned in shallow mode, which reduces the amount of space consumed by its history.  However, this prevents you from making normal commits and contributions to Mbed OS.  If you want to make contributions to Mbed, you will need to convert this repo to a full Git repo.  

To do that, go into the mbed-os folder and run the following commands (from [here](https://stackoverflow.com/a/17937889/7083698)):
```
git fetch --unshallow
git config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
git fetch origin
git checkout master
git reset --hard origin/master
git config -f .gitmodules submodule.mbed-os.shallow false
```
That will get you on a master branch that matches master branch on this repo, and you can make commits, PRs, and forks like normal.
