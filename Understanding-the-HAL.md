_**Jump to section**_
* [Using µCNC](#Using-µCNC)
   * [µCNC HAL](#µCNC-HAL)
   * [The microcontroller HAL](#The-microcontroller-HAL)

# µCNC HAL (Hardware Abstraction Layer)
µCNC has two HAL. The first is the microcontroller HAL that provides the abstraction layer needed to use all the core CNC controlling functionalities in any microcontroller/PC board. The second one is the kinematics HAL that translates how the machine converts linear actuators/steps in to Cartesian space coordinates and the mechanical motions of the machines.
In this page we will be looking at the different possibilities and configurations for both HAL's.

## The microcontroller HAL
This HAL is actually composed of two parts. The MCU and the board/kit. 
   * The MCU defines all the basic functions required by the µCNC to write and read on and from the microcontroller I/O. These functions include for example how to set or clear an output pin or read from an input pin.
   * The board contains all the definitions needed to map the µCNC internal named pins to the microcontroller physical pins.

The way to implement/code this completely free. The only thing µCNC needs to know is that when it want's to set the step pin of motor 0 high it has to call: 
```mcu_set_output(STEP0);```

### Naming conventions 
µCNC sets a list of names that are used by the core functions to tell the microcontroller what to do.
These are the fixed names used internally:

#### Output pins - special
+ ```STEP#``` pin defines the step output pin that controls linear actuator driver.
   + ```STEP0 to STEP5``` are the output pins to control the step signal up to 6 independent drivers.
   + ```STEP6 and STEP7``` are the output pins used as shadow registers to drive dual drive linear actuators.
+ ```DIR#``` pin defines the dir output pin that controls the linear actuator driver.
   + ```DIR0 to DIR5``` are the output pins to control the direction signal up to 6 independent drivers
+ ```STEP#_EN``` pin defines the enable output pin that controls the linear actuator driver.
   + ```STEP0_EN to STEP5_EN``` are the output pins to control the enable signal up to 6 independent drivers.
+ ```TX``` pin defines the UART port tx pin.

#### Output pins - generic
+ ```PWM#``` pin defines a pwm output pin.
   + ```PWM0 to PWM15``` are the pwm output pins.
+ ```DOUT#``` pin defines a generic output pin.
   + ```DOUT0 to DOUT15``` are the generic output pins.

#### Input pins - special
+ ```LIMIT_#``` pin defines the input pin that controls end-stop switch detection.
   + ```LIMIT_X```, ```LIMIT_Y```, ```LIMIT_Z```, ```LIMIT_A```, ```LIMIT_B```, ```LIMIT_C```, ```LIMIT_X2```, ```LIMIT_Y2``` and ```LIMIT_Z2```.
+ ```ESTOP```, ```SAFETY_DOOR```, ```FHOLD``` and ```CS_RES``` pin defines the input pins that controls user actions and safety features.
+ ```PROBE``` pin defines the input pin used for probing and tool length detection.
+ ```RX``` pin defines the UART port rx. 

#### Input pins - generic
+ ```ANALOG#``` pin defines an analog input pin.
   + ```ANALOG0 to ANALOG15``` are the analog input pins.
+ ```DIN#``` pin defines a generic input pin.
   + ```DIN0 to DIN15``` are the generic input pins.
pin.

### Creating the HAL for a custom MCU 
Before creating a custom HAL for a custom board/microcontroller the microcontroller must have the following hardware features available: 
   * An interruptable timer
   * A communication port with some sort of interrupt on data receive hardware (optional: a complete software implementation is possible but at very slow transmission rates)
   * A non volatile memory if you need to store the configuration parameter (optional: is possible to work without this feature)
   * PWM hardware IO (optional: is possible to work without this feature)
   * Input pins with interrupt on change (optional: is possible to work without this feature by using only soft pooling)

   **1. Implement all functions defined in the mcu.h** 
   All functions defined by the ```muc.h``` must be implemented. These are: 
