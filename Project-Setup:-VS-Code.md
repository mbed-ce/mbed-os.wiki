This page will show you how to take an existing Mbed CE project and develop it using the VS Code IDE.

## Setting Up VS Code

1. If you don't have VS Code, you'll need to install it per the instructions [here](https://code.visualstudio.com/download).  Open it, and go through the getting started wizard according to your preferences.
2. Go to the Extensions menu on the left, then search for and install the following extensions:
    - C/C++
    - CMake Tools (allows building CMake projects)
    - CMake (syntax higlighting for CMake)
    - Cortex-Debug (allows VS Code to connect to an embedded GDB server).  NOTE: If you have GDB 8 (common in older GNU ARM toolchains) you will need to install version 1.4.4 of this extension, future versions dropped support for it.  

## Loading your Project
1. Go to File > Open Folder, and browse to the root directory of the Mbed project
2. Click Yes to the trust dialog

![image](https://user-images.githubusercontent.com/2099358/187103861-db95c0e7-0ecc-487c-bd4b-e0eee3d584fe.png)

3. Close the "Would you like to configure CMake project" popup on the bottom right, we'll be doing this manually.
4. Click on the bottom bar where it says "No Kit Selected". Then, choose "[Unspecified]" from the menu (the Mbed build scripts will find the compilers).

![image](https://user-images.githubusercontent.com/2099358/187104010-6e70cbc4-de34-4a9a-a14c-194ceaf472aa.png)

5. If the project does not already have a cmake-variants.yaml file, you will need to create one.  This file does two things: it lists the build types (develop, debug, release) that the project can be built as, and it also supplies the CMake options for each Mbed target that you want to build for.  Here's a template for you to use:

```yaml
buildType:
  default: Develop
  choices:
    Develop:
      short: Develop
      long: Emit debug information but also optimize
      buildType: Develop
    Debug:
      short: Debug
      long: Emit debug information and don't optimize
      buildType: Debug
    Release:
      short: Release
      long: Optimize generated code
      buildType: Release
board:
  default: YOUR_MBED_TARGET
  choices:
    YOUR_MBED_TARGET:
      short: YOUR_MBED_TARGET
      settings:
        MBED_TARGET: YOUR_MBED_TARGET
        UPLOAD_METHOD: YOUR_UPLOAD_METHOD
```

Just replace `YOUR_MBED_TARGET` with your Mbed target name (e.g. `LPC1768` or `NUCLEO_L452RE_P`), and replace `YOUR_UPLOAD_METHOD` with your [upload method name](https://github.com/mbed-ce/mbed-os/wiki/Upload-Methods) (e.g. `MBED` or `OPENOCD`).

Later on, if you want your project to support multiple different Mbed targets, you can add them to this file.

6. Now, select your variant. Use Ctrl-Shift-P and find CMake: Select Variant. Then choose the variant you want.  I'd recommend starting with the Develop one for general use.

![image](https://user-images.githubusercontent.com/2099358/187105071-fa37083f-8380-458c-94e3-1126491a2b18.png)
![image](https://user-images.githubusercontent.com/2099358/187105153-e4ac9be5-bdc5-42df-86dd-837224039bcd.png)

7.  If all goes well, you should see the CMake project successfully configure and load.  If not, you may need to double-check the [toolchain setup guide](https://github.com/mbed-ce/mbed-os/wiki/Toolchain-Setup-Guide) to make sure everything is set up OK.

NOTE: When working with Mbed projects, "CMake: Delete Cache and Reconfigure" is your friend if things break.  If your project did not find the compilers successfully, or things moved on the disk, or you're getting other errors, make it your first recourse to try this option.
