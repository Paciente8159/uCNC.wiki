# µCNC Modules

µCNC has some very basic modules that allow the user to customize the build to fit specific machine needs.
These modules work like small lego pieces that can be combined to perform certain tasks.
I'll try to show some possibilities for these modules.
Currently there are 2 modules available: The encoder and de PID module.

_Note: These modules are still under development and can suffer modifications in a near future._

## µCNC Encoder module

The encoder module is the simplest of the available modules. It can work as an directional encoder or a simple counter. It supports up two 8 encoders/counters. Each encoder is defined by PULSE pin and a DIR pin.

### Preparing your board
First you must make sure you have available pins on your board and they are configured properly. For each encoder you will need at least an ISR capable DIN pin (PIN0-7) and a directional PIN (preferably a non ISR pin line DIN8-15) if the encoder needs to work has a directional encoder.
Go to your board file and map the pins you need. To configure your boardmap file read the [customizing](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing) page. Depending on your board/MCU specific definitions may be needed.

### Modify cnc_hal_config.h
To define 1 encoder open `cnc_hal_config.h` first set the number of encoders to 1.

`#define ENCODERS 1`

Next you need to set the PULSE and DIR pins by connecting them to a pair of DIN pins in the HAL.
_Note: PULSE pin should be connected to a ISR capable DIN(0-7) pin and the ISR must be active for that pin_
_Note2: DIR pin should be connected to a non ISR capable DIN(8-16) pin_
_Note3: Both pins must be defined in the respective boardmap for your board file_

