# µCNC for AVR
µCNC for AVR can be configured/customized to fit different AVR powered boards other than Arduino UNO.

## Understanding the boardmap file

µCNC for AVR is designed so that a single file defines the way the board links to the HAL interface and is then used by the core code to control the CNC machine.
µCNC HAL uses some fixed naming conventions to map the MCU i/o to the core and autogenerate the needed code.

## Naming conventions

### Output pins - special
+ STEP# pin defines the step output pin that controls linear actuator driver.
   + STEP0 to STEP5 are the output pins to control the step signal up to 6 independent drivers.
   + STEP6 and STEP7 are the output pins used as shadow registers to drive dual drive linear actuators.
+ DIR# pin defines the dir output pin that controls the linear actuator driver.
   + DIR0 to DIR5 are the output pins to control the direction signal up to 6 independent drivers
+ STEP_EN# pin defines the enable output pin that controls the linear actuator driver.
   + STEP_EN0 to STEP_EN5 are the output pins to control the enable signal up to 6 independent drivers.
+ TX pin defines the UART port tx pin.

### Output pins - generic
+ PWM# pin defines a pwm output pin.
   + PWM0 to PWM15 are the pwm output pins.
+ DOUT# pin defines a generic output pin.
   + DOUT0 to DOUT15 are the generic output pins.

### Input pins - special
+ LIMIT_# pin defines the input pin that controls end-stop switch detection.
   + LIMIT_X, LIMIT_Y, LIMIT_Z, LIMIT_A, LIMIT_B and LIMIT_C.
+ ESTOP, SAFETY_DOOR, FHOLD and CS_RES pin defines the input pins that controls user actions and safety features.
+ PROBE pin defines the input pin used for probing and tool length detection.
+ RX pin defines the UART port rx. 

### Input pins - generic
+ ANALOG# pin defines an analog input pin.
   + ANALOG0 to ANALOG15 are the analog input pins.
+ DIN# pin defines a generic input pin.
   + DIN0 to DIN15 are the generic input pins.
pin.

Taking the ```boardmap_grbl.h``` file inside ```uCNC\mcus\avr folder``` has an example lets walk through each section of the file.

### Configure IO pin
An HAL pin need to be mapped to a physical IO pin. The way this is done is by defining the IO PORT and BIT.

```
//set pin D2 as STEP0 (output pin) 
#define STEP0_PORT D
#define STEP0_BIT 2
//set pin B1 as LIMIT_X (input pin) 
#define LIMIT_X_PORT B
#define LIMIT_X_BIT 1
```