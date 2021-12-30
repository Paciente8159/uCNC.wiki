_µCNC for SAMD21 can be configured/customized to fit different SAMD21 powered boards other than Arduino Zero and M0_

_**Jump to section**_
* [Understanding the HAL for SAMD21](#understanding-the-hal-for-SAMD21)
   * [Naming conventions](#Naming-conventions)
* [Customizing boardmap](#Customizing-boardmap)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)

# Understanding the HAL for SAMD21

## Naming conventions

µCNC for SAMD21 is designed so that a single file defines the way the board links to the HAL interface and is then used by the core code to control the CNC machine.
µCNC HAL uses some fixed naming conventions to map the MCU i/o to the core HAL and autogenerate the needed code.

## Naming conventions

### Output pins - special
+ ```STEP#``` pin defines the step output pin that controls linear actuator driver.
   + ```STEP0 to STEP5``` are the output pins to control the step signal up to 6 independent drivers.
   + ```STEP6 and STEP7``` are the output pins used as shadow registers to drive dual drive linear actuators.
+ ```DIR#``` pin defines the dir output pin that controls the linear actuator driver.
   + ```DIR0 to DIR5``` are the output pins to control the direction signal up to 6 independent drivers
+ ```STEP#_EN``` pin defines the enable output pin that controls the linear actuator driver.
   + ```STEP0_EN to STEP5_EN``` are the output pins to control the enable signal up to 6 independent drivers.

### Input pins - special
+ ```LIMIT_#``` pin defines the input pin that controls end-stop switch detection.
   + ```LIMIT_X```, ```LIMIT_Y```, ```LIMIT_Z```, ```LIMIT_A```, ```LIMIT_B```, ```LIMIT_C```, ```LIMIT_X2```, ```LIMIT_Y2``` and ```LIMIT_Z2```.
+ ```ESTOP```, ```SAFETY_DOOR```, ```FHOLD``` and ```CS_RES``` pin defines the input pins that controls user actions and safety features.
+ ```PROBE``` pin defines the input pin used for probing and tool length detection.

### COM pins - special
+ ```TX``` pin defines the UART port tx pin.
+ ```RX``` pin defines the UART port rx.
+ ```USB_DP``` pin defines the USB D+ port pin.
+ ```USB_DM``` pin defines the USB D- port pin.

### Output pins - generic
+ ```PWM#``` pin defines a pwm output pin.
   + ```PWM0 to PWM15``` are the pwm output pins.
+ ```DOUT#``` pin defines a generic output pin.
   + ```DOUT0 to DOUT15``` are the generic output pins.

### Input pins - generic
+ ```ANALOG#``` pin defines an analog input pin.
   + ```ANALOG0 to ANALOG15``` are the analog input pins.
+ ```DIN#``` pin defines a generic input pin.
   + ```DIN0 to DIN15``` are the generic input pins.
pin.

## Configure IO pin
An HAL pin need to be mapped to a physical IO pin. The way this is done is by defining the IO PORT and BIT. This must be performed for **every** used pin

```
//set pin D2 as STEP0 (output pin) 
#define STEP0_PORT A
#define STEP0_BIT 2
//set pin B1 as LIMIT_X (input pin) 
#define LIMIT_X_PORT B
#define LIMIT_X_BIT 12
//set pin B3 as PWM0 (pwm output pin) 
#define PWM0_PORT A
#define PWM0_BIT 8
```

## Input pin options
All input pins can have a weak pull-up activated to drive them high if unconnected.

To activate this option to a pin just declare:
```
//activates LIMIT_X pin weak pull-up 
#define LIMIT_X_PULLUP
```

All pins all repeatedly read by a soft polling routine. But for special function pins an interrupt driven event to force a reading and respective action can be also activated. This causes the response to be immediate and not depend on the pin reading routine cycle.
SAMD21 has 16 External Interrupts that can be assign to one input of a single port. For example External Interrupt 0 can only be assigned to pin 0 of one of the Ports (A or B or C or ...). For Arduino M0 the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/Arduino-M0-pinout.jpg).
![Arduino M0 pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/Arduino-M0-pinout.jpg)

### External interrupt feature
1. The interrupt on change feature can be configured declaring the µCNC ISR.
For example:
```
//On SAMD21 to enable LIMIT_X interrupt on change feature just declare the ISR. 
//Since LIMIT_X was assigned to PIN B12 this will activate External Interrupt 12 to Port B
#define LIMIT_X_ISR
``` 

## Configure communications
By default SAMD21 uses the internal USB hardware capabilities via tinyUSB to create a virtual COM port used to send and receive commands. 
The possibility to use a common USART/UART port has not yet been implemented.

## Configure pwm clock
To configure the pwm clock, the used channel, alternative functions mux and timer must be supplied. To find the used channel register and timer we must check the MCU datasheet. Looking at the pin mapping shown above for SAMD21 and knowing that we are going to use pin A16 has the spindle pwm control we can see that the pwm on that pin is generated via Timer2 - Channel 0.
```
/Setup PWM 
#define PWM0_BIT 16	   //assigns PWM0 pin
#define PWM0_PORT A	   //assigns PWM0 port
#define PWM0_CHANNEL 0 //assigns PWM0 channel
#define PWM0_TIMER 2   //assigns PWM0 timer
#define PWM0_MUX E	   //assigns PWM0 mux
```

## Configure analog channel
Although not used anywhere inside µCNC reading analog pins is possible. Beside configuring the pin like an input pin, two more definitions are needed to configure the SAMD21 analog reading. These are setting the channel and the desired prescaller for the conversion. For example on SAMD21 AIN5 (Analog channel 5) is on pin A5. To configure it as µCNC's ANALOG0 input add the following code to the boardmap file:
```
#define ANALOG0_BIT 5
#define ANALOG0_PORT A
#define ANALOG0_CHANNEL 5 //SAMD21 channel 0
```
To make a read just do
```
uint8_t value = mcu_get_analog(ANALOG0);
```

## Configure step generator timer
All step and dir pins are modified inside a timer ISR (µCNC's heartbeat). For this a **free (_unused_) 16-bit timer** inside SAMD21 must be chosen. By default Timer5 is used unless specified.
```
//Use TIMER2
#define ITP_TIMER 3 //(2-#depends on the specific MCU)
```
In this example we used Timer5 since Timer2 was already in use by PWM0, and should not be used for this function.
