_µCNC for LPC176x can be configured/customized to fit different LPC176x powered boards other than Panucatt Re-Arm board_

_**Jump to section**_
* [Customizing boardmap](#Customizing-boardmap)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)

# Customizing boardmap
µCNC for LPC176x is like for AVR but takes an extra step if you are using a board with a different LPC176x flavor other then the LPC1768 used in the Panucatt Re-Arm board. It's necessary to create the boiler-plate project to fit your particular MCU. The Re-Arm source code is a good example on how to implement this. It's mostly written in plain C and it's a mix of bare-metal and HAL middleware.
The only stack used is the tinyUSB library for the USB VCP port that works on a wide range of MCU's.
The pinout configuration follows (almost all of) the Re-Arm for RAMPS pinout.

## Configure IO pin
An HAL pin need to be mapped to a physical IO pin. The way this is done is by defining the IO PORT and BIT. This must be performed for **every** used pin

```
//set pin 2.1 as STEP0 (output pin) 
#define STEP0_BIT 1	 // assigns STEP0 pin
#define STEP0_PORT 2 // assigns STEP0 port
//set pin 1.24 as LIMIT_X (input pin) 
#define LIMIT_X_BIT 24 // assigns LIMIT_X pin
#define LIMIT_X_PORT 1 // assigns LIMIT_X port
//set pin 2.4 as PWM0 (pwm output pin) 
#define PWM1_BIT 4	// assigns PWM1 pin
#define PWM1_PORT 2 // assigns PWM1 pin
```

## Input pin options
All input pins can have a weak pull-up activated to drive them high if unconnected.

To activate this option to a pin just declare:
```
//activates LIMIT_X pin weak pull-up 
#define LIMIT_X_PULLUP
```

All pins all repeatedly read by a soft polling routine. But for special function pins an interrupt driven event to force a reading and respective action can be also activated. This causes the response to be immediate and not depend on the pin reading routine cycle.
LPC176x has 2 Interrupt on change Ports (0 and 2) that can enabled. For Re-Arm the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/re-arm-lpc1768-pinout.jpg).

![Re-Arm pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/re-arm-lpc1768-pinout.jpg)

### External interrupt feature
1. The interrupt on change feature can be configured declaring the µCNC ISR.
For example:
```
//On Re-Arm to enable LIMIT_X interrupt on change feature just declare the ISR. 
// LIMIT_X pin must be assigned to one of the interruptable Ports (0 or 2)
#define LIMIT_X_ISR
``` 

## Configure communications
By default Re-Arm uses the internal USB hardware capabilities and a CDC/VCP infrastructure provided by tinyUSB to create a virtual COM port used to send and receive commands. 
Besides that there is the possibility to use a common UART port has the communication port of µCNC.
Besides configuring TX and RX pin, the number of the used UART port must also be defined. The value must be equal to the UART port number.
```
#define RX_BIT 3
#define TX_BIT 2
#define RX_PORT 0
#define TX_PORT 0
// only uncomment this if other port other then 0 is used
//#define COM_NUMBER 0
```

## Configure pwm output
To configure the pwm ouput, the used channel be supplied (besides the normal pin definition). To find the used channel register and timer we must check the MCU datasheet. Looking at the pin mapping for Re-Arm and the datasheet and knowing that we are going to use pin 2.5 has the spindle pwm control we can see that the pwm on that pin uses Channel 6 of the PWM generator.
```
/Setup PWM 
#define PWM0_BIT 5	//assigns PWM0 pin 
#define PWM0_PORT 2 //assigns PWM0 pin 
#define PWM0_CHANNEL 6 
```

## Configure analog channel
Not implemented yet.


## Configure step generator timer
All step and dir pins are modified inside a timer ISR (µCNC's heartbeat). For this a **free (_unused_) timer** inside LPC176x must be chosen. By default Timer0 is used unless specified. If using servo pins a SERVO_TIMER should also be defined. By default Timer 2 is used for this function.
```
// Timer 1 is used by default
//#define ITP_TIMER 0
```

```
// SERVO Timer 2 is used by default
//#define SERVO_TIMER 2
```
