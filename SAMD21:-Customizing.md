_µCNC for SAMD21 can be configured/customized to fit different SAMD21 powered boards other than Arduino Zero and M0_

_**Jump to section**_
* [Customizing boardmap](#Customizing-boardmap)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)

# Customizing boardmap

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
