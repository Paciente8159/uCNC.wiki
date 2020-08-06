_**Jump to section**_
* [Using µCNC](#Using-µCNC)
   * [µCNC HAL](#µCNC-HAL)
   * [The microcontroller HAL](#The-microcontroller-HAL)

# µCNC HAL
µCNC has 2 HAL. The first is the microcontroller HAL that provides the abstraction layer needed to use all the core CNC controlling functionalities in any microcontroller/PC board. The second one is the kinematics HAL that translates how the machine converts linear actuators/steps in to Cartesian space coordinates and the mechanical motions of the machines.
In this page we will be looking at the different possibilities and configurations for both HAL's.

## The microcontroller HAL
This HAL is actually composed of two parts. The MCU and the board it self. 
   * The MCU defines all the basic functions required by the µCNC to write and read on and from the MCU IO. It implements the functions declared in the mcu.h for each microcontroller. These functions include how to set or clear an output pin or read from an input pin.
   * The board contains all the definitions needed to map the µCNC named pins to the microcontroller physical pins.

The way to implement/code this completely free. The only thing µCNC needs to know is that when it want's to set the step pin of motor 0 high it has to call:
```mcu_set_output(STEP0);```
