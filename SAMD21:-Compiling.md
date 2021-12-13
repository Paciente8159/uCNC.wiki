_µCNC for SAMD21can be built this way_

## Method one - Using the makefile (preferred)

1. Download and install GCC tools for ARM inside your PC. You can download the latest version of GCC tool for ARM from [here](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads).
   * If your are compiling with this method on a Windows machine you will also need to install Make. You can download Make for Windows from [here](http://gnuwin32.sourceforge.net/packages/make.htm) and CoreUtils [here](http://gnuwin32.sourceforge.net/packages/coreutils.htm).
2. Go to the ```uCNC folder``` and edit the board ```cnc_config.h file``` if you need to select a different ARM board. µCNC is configured by default to mimic ```Grbl``` pin configuration in the Arduino UNO board.
3. If your board has/doesn't have a bootloader then the linker script ```samd21.ld``` file must be modified too. By default the firmware will be loaded to address 0x2000. This is modified in line 14 of the file (the ORIGIN parameter must be adjusted, LENGTH parameter can be left unchanged).
`FLASH (rx)     : ORIGIN = 0x00002000, LENGTH = 248K`
3. Open a command console inside ```makefiles/samd21``` folder and run ```make clean all```
4. If everything went well you should have a hex file inside ```makefiles/samd21/build``` folder.
5. Now just upload µCNC to your board using an appropriate tool and programmer. I use [BOSSA](https://www.shumatech.com/web/products/bossa) to upload the firmware via bootloader. **DO NOT FORGET TO SET THE PROPER OFFSET FOR YOUR BOARD OR YOU WILL ERASE THE BOOTLOADER**