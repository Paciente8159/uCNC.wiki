_µCNC for STM32F10x can be built in several ways of ways_

## Method one - using an IDE

If using STM32CubeMX a project file for several IDE can also be generated. Follow the instruction on the [customization page](https://github.com/Paciente8159/uCNC/wiki/STM32F10x:-Customizing).
Open the project in your IDE, build and upload the code.

## Method two - Using the makefile

1. Download and install GCC tools for ARM inside your PC. You can download the latest version of GCC tool for ARM from [here](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads).
   * If your are compiling with this method on a Windows machine you will also need to install Make. You can download Make for Windows from [here](http://gnuwin32.sourceforge.net/packages/make.htm) and CoreUtils [here](http://gnuwin32.sourceforge.net/packages/coreutils.htm).
2. Go to the ```uCNC folder``` and edit the board ```cnc_config.h file``` if you need to select a different ARM board. µCNC is configured by default to mimic ```Grbl``` pin configuration in the Arduino UNO board.
3. Go to the ```uCNC/mcus/stm32f10x folder```.
   * If a new makefile was generated with CubeMX you need to edit it to include the µCNC source code and includes. 
4. Open a command console inside ```makefiles/stm32f103``` folder and run ```make clean all```
5. If everything went well you should have a hex file inside ```makefiles/stm32f103/build``` folder.
6. Now just upload µCNC to your board using an appropriate tool and programmer.