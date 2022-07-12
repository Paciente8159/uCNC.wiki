_µCNC for ESP8266 can be configured/customized to fit different ESP8266 powered boards other than Arduino WeMos D1_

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
Digital pins are in "PORT" D and Analog pins are in "PORT" A

```
//set pin D2 as STEP0 (output pin) 
#define STEP0_BIT 16 // assigns STEP0 pin
#define STEP0_PORT D // assigns STEP0 port
//set pin B3 as PWM0 (pwm output pin) 
#define PWM0_BIT 2  // assigns PWM0 pin
#define PWM0_PORT D // assigns PWM0 pin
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
//On ESP8266 to enable LIMIT_X interrupt on change feature just declare the ISR. 
//Since LIMIT_X must be assigned to a pin
#define LIMIT_X_ISR
``` 

## Configure communications
By default ESP8266 uses the UART0 port. It also makes available a telnet server to be able to connect via WiFi. If not configured an ESP8266 WiFi network will be available. To access the WiFi setup connect to this network then open a browser and navigate to 192.168.4.1. Configure your home network parameters there. The device will then connect to your home WiFi and you will be able to communicate with it via telnet.

## Configure pwm clock
On the ESP8266 due to the lack of periferals and timers the PWM is software generated. Besides defining the IO pins nothing else is needed.

## Configure analog channel
This is not implemented yet

## Configure step generator timer
All step and dir pins are modified inside a timer ISR (µCNC's heartbeat). In the ESP8266 only one timer is available. It is not possible to customize the Timer used.
