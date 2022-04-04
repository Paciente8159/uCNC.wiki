_µCNC for STM32F10x can be configured/customized to fit different STM32F10x powered boards other than Blue Pill_

_**Jump to section**_
* [Customizing boardmap](#Customizing-boardmap)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)

# Customizing boardmap
µCNC for STM32F1x/STM32F4x is like for AVR but takes an extra step if you are using a board with a different STM32F1x/STM32F4xflavor other then the STM32F10x03C8 used in the Blue Pill board. It's necessary to create the boiler-plate project to fit your particular MCU. The Blue Pill source code is a good example on how to implement this. It's mostly written in plain C and it's mainly bare-metal (no vendor HAL or middleware).
The only stack used is the tinyUSB library for the USB VCP port that works on a wide range of MCU's.
The pinout configuration follows (almost all of) the STM32 Grbl pinout.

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
STM32F1x/STM32F4x has 16 External Interrupts that can be assign to one input of a single port. For example External Interrupt 0 can only be assigned to pin 0 of one of the Ports (A or B or C or ...). For Blue Pill the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/stm32-blue-pill-pinout.png).
![Blue Pill pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/stm32-blue-pill-pinout.png)

For Black Pill the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/stm32-black-pill-pinout.png).
![Black Pill pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/stm32-black-pill-pinout.png)


### External interrupt feature
1. The interrupt on change feature can be configured declaring the µCNC ISR.
For example:
```
//On Blue Pill to enable LIMIT_X interrupt on change feature just declare the ISR. 
//Since LIMIT_X was assigned to PIN B12 this will activate External Interrupt 12 to Port B
#define LIMIT_X_ISR
``` 

## Configure communications
By default Blue Pill uses the internal USB hardware capabilities and a CDC/VCP infrastructure provided by tinyUSB to create a virtual COM port used to send and receive commands. 
Besides that there is the possibility to use a common USART/UART port has the communication port of µCNC.
Besides configuring TX and RX pin, the number of the used USART/UART port must also be defined. The value must be equal to the USART port number. This will make µCNC use the USART port instead of USB VCP at the expense of a stepper pinout.
```
//On the STM32 always use sync TX UART (async doesn't work well)
#ifdef COM_PORT
#define TX_BIT 9
#define TX_PORT A
#define RX_BIT 10
#define RX_PORT A
#else
#define USB_DM_BIT 11
#define USB_DM_PORT A
#define USB_DP_BIT 12
#define USB_DP_PORT A
#define STEP4_BIT 3	   //assigns STEP4 pin
#define STEP4_PORT A   //assigns STEP4 port
#define DIR4_BIT 7	   //assigns DIR4 pin
#define DIR4_PORT A	   //assigns DIR4 port
#define LIMIT_B_BIT 11 //assigns LIMIT_A pin
#define LIMIT_B_PORT B //assigns LIMIT_A port
#define LIMIT_B_PULLUP
#define LIMIT_B_ISR
#endif
```

## Configure pwm clock
To configure the pwm clock, the used channel and timer must be supplied. To find the used channel register and timer we must check the MCU datasheet. Looking at the pin mapping shown above for Blue Pill and knowing that we are going to use pin A8 has the spindle pwm control we can see that the pwm on that pin is generated via Timer1 - Channel 1.
```
/Setup PWM 
#define PWM0_BIT 8	//assigns PWM0 pin 
#define PWM0_PORT A //assigns PWM0 pin 
#define PWM0_CHANNEL 1 
#define PWM0_TIMER 1 
```

## Configure analog channel
Although not used anywhere inside µCNC reading analog pins is possible. Beside configuring the pin like an input pin, two more definitions are needed to configure the AVR analog reading. These are setting the channel and the desired prescaller for the conversion. For example on STM32F1 ADC0 (Analog channel 0) is on pin A0. To configure it as µCNC's ANALOG0 input add the following code to the boardmap file:
```
#define ANALOG0_BIT 0
#define ANALOG0_PORT A
#define ANALOG0_CHANNEL 0 //STM32F1 channel 0
```
To make a read just do
```
uint8_t value = mcu_get_analog(ANALOG0);
```

## Configure step generator timer
All step and dir pins are modified inside a timer ISR (µCNC's heartbeat). For this a **free (_unused_) 16-bit timer** inside STM32F1x/STM32F4x must be chosen. By default Timer1 is used unless specified.
```
//Use TIMER2
#define ITP_TIMER 2 //(2-#depends on the specific MCU)
```
In this example we used Timer2 since Timer1 was already in use by PWM0.
