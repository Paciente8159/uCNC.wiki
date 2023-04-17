_µCNC for RP2040 can be built this way_

## Method one - Arduino IDE (preferred)

1. Get [Arduino IDE](https://www.arduino.cc/en/software) and install it.
1. If you are using µCNC v1.6 or newer you also have to add the tinyUSB library for µCNC. Download the latest zipped version form [here](https://github.com/Paciente8159/uCNC-tinyusb) and on Arduino IDE add the library by going to `Sketch>Include Library>Add .ZIP library`.
2. If you don't have, install RP2040 with Arduino board manager has explained [here](https://github.com/earlephilhower/arduino-pico/#installation)
3. Go to uCNC folder and open uCNC.ino sketch.
4. Edit ```cnc_config.h file``` and ```cnc_hal_config.h file``` to fit your needs and board.
5. Compile the sketch and upload it to your board (via UF2).

_**Notes:** Your board should have USART and USB support options disabled. µCNC takes care of these by it's own._

## Method two - PlatformIO (has issues)
**WARNING:** _There seems to be some issue with USB recognition when the program is compiled with PIO. Some programs recognize it and others don't. This seems to be a PIO related issue._

1. Get [Visual Studio Code](https://code.visualstudio.com/download) and install it.
2. Install the PlatformIO extension.
3. Open uCNC folder in VSCode.
4. Edit ```cnc_config.h file``` and ```cnc_hal_config.h file``` to fit your needs and board.
5. If needed edit the platformio.ini file environment for your board. Compile the sketch and upload it to your board.
