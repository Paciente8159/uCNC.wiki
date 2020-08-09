_µCNC for STM32F10x can be configured/customized to fit different STM32F10x powered boards other than Blue Pill_

_**Jump to section**_
* [Understanding the HAL for STM32F10x](#understanding-the-hal-for-STM32F10x)
   * [Naming conventions](#Naming-conventions)
* [Customizing boardmap](#Customizing-boardmap)
   * [STM32CubeMX initialization code generator](#STM32CubeMX-initialization-code-generator)
      * [Modify the startup asm file](#Modify-the-startup-asm-file)
      * [Add µCNC to main](#Add-µCNC-to-main)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)

# Understanding the HAL for STM32F10x

## Naming conventions

µCNC for STM32F10x is designed so that a single file defines the way the board links to the HAL interface and is then used by the core code to control the CNC machine.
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
+ ```TX``` pin defines the UART port tx pin.

### Output pins - generic
+ ```PWM#``` pin defines a pwm output pin.
   + ```PWM0 to PWM15``` are the pwm output pins.
+ ```DOUT#``` pin defines a generic output pin.
   + ```DOUT0 to DOUT15``` are the generic output pins.

### Input pins - special
+ ```LIMIT_#``` pin defines the input pin that controls end-stop switch detection.
   + ```LIMIT_X```, ```LIMIT_Y```, ```LIMIT_Z```, ```LIMIT_A```, ```LIMIT_B```, ```LIMIT_C```, ```LIMIT_X2```, ```LIMIT_Y2``` and ```LIMIT_Z2```.
+ ```ESTOP```, ```SAFETY_DOOR```, ```FHOLD``` and ```CS_RES``` pin defines the input pins that controls user actions and safety features.
+ ```PROBE``` pin defines the input pin used for probing and tool length detection.
+ ```RX``` pin defines the UART port rx. 

### Input pins - generic
+ ```ANALOG#``` pin defines an analog input pin.
   + ```ANALOG0 to ANALOG15``` are the analog input pins.
+ ```DIN#``` pin defines a generic input pin.
   + ```DIN0 to DIN15``` are the generic input pins.
pin.

# Customizing boardmap
µCNC for STM32F10x is like for AVR but takes an extra step if you are using a board with a different STM32F10x flavor other then the STM32F10x03C8 used in the Blue Pill board. It's necessary to create the boiler-plate project to fit your particular MCU. If you want to use USB port it's advisable to use STM's [CubeMX tool](https://www.st.com/en/development-tools/stm32cubemx.html).

## STM32CubeMX initialization code generator
Generate a new project with the initialization code need to use run the code inside you microcontroller. The only thing you need to configure on this project is the XTAL pins(RCC-HSE)/System clock configuration. If using USB VCP also configure the USB port and USB device middleware needed to generate the code initialization. You don't need to configure any other pins. The mcumap_stm32f1 files will do this for you.

After this initial step you will have a folder with all the libraries, startup code, and main file needed to run µCNC. Some minor modifications to the files are needed.

### Modify the startup asm file
Modify the generated .s file and replace all:
  - Timer IRQ Handler functions by `mcu_timer_isr`
  - USART/UART Handler functions by `mcu_serial_isr`
  - External Interrupt Line IRQ Handler functions by `mcu_input_isr`

### Add µCNC to main
Go to the `Src` folder path and open `main.c` file.
Add the needed `#include "cnc.h"` at the beginning of the file and after the MX HAL initialization code right before the `while(1)` loop add the the two functions needed to run µCNC:

```
while(1)
{
}
```
becomes

```
cnc_init();
while(1)
{
   cnc_run();
}
```

Taking the ```boardmap_bluepill.h``` file inside ```uCNC\mcus\avr folder```, has an example lets walk through each section of the file.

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
STM32F10x has 16 External Interrupts that can be assign to one input of a single port. For exemple External Interrupt 0 can only be assinged to pin 0 of one of the Ports (A or B or C or ...). For Blue Pill the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/stm32-blue-pill-pinout.png).
![Blue Pill pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/stm32-blue-pill-pinout.png)

### External interrupt feature
1. The interrupt on change feature can be configured declaring the µCNC ISR.
For example:
```
//On Blue Pill to enable LIMIT_X interrupt on change feature just declare the ISR. 
//Since LIMIT_X was assigned to PIN B12 this will activate External Interrupt 12 to Port B
#define LIMIT_X_ISR
``` 

## Configure communications
By default Blue Pill uses the internal USB hardware capabilities and a CDC/VCP infraestructure provided by STM32CubeMX to create a virtual COM port used to send and receive commands. 
Besides that there is the possibility to use a common USART/UART port has the communication port of µCNC.
Besides configuring TX and RX pin, the number of the used USART/UART port must also be defined. The value must be equal to the USART port number. This will make µCNC use the USART port instead of USB VCP.
```
//Use USART1 
#define TX_BIT 9 
#define TX_PORT A 
#define RX_BIT 10 
#define RX_PORT A 
#define COM_PORT 1 //(USART1)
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
_Just a quick note. Later the PWM0 is assigned to SPINDLE in the ```config.h``` but this the side of the code connection to the HAL._

## Configure analog channel
This is yet to develop.

## Configure step generator timer
All step and dir pins are modified inside a timer ISR (µCNC's heartbeat). For this a **free (_unused_) 16-bit timer** inside STM32F10x must be chosen. By default Timer1 is used unless specified.
```
//Use TIMER1
#define TIMER_NUMBER 2 //(2-#depends on the specific MCU)
```
In this example we used Timer2 since Timer1 was already in use by PWM0.
