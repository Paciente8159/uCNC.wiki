_µCNC for RP2040 can be configured/customized to fit different boards like Pico and Pico W_

_**Jump to section**_
* [Customizing boardmap](#Customizing-boardmap)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)
   * [Configure servo pins](#Configure-servo-pins)

# Customizing boardmap
µCNC for RP2040 can be customized either using the [Web Config Tool](https://paciente8159.github.io/uCNC-config-builder/) or by manually modifing the source code files.
For the latest method most configurations are performed on cnc_config.h and cnc_hal_config.h files in the root of the project. Pin assigning should be done in the corresponding boardmap file inside the uCNC/src/hal/boards/rp2040/ directory and then the respective board file.

## Configure IO pin
This is similar to the [general customization instructions](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#configure-io-pin)

## Input pin options

### Weak input pull-ups
All input pins can have a weak pull-up activated to drive them high if unconnected.
This is similar to the [general customization instructions](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#weak-input-pull-ups)

### External interrupt feature
All pins all repeatedly read by a soft polling routine. But for special function pins an interrupt driven event to force a reading and respective action can be also activated. This causes the response to be immediate and not depend on the pin reading routine cycle.
To make an input pin interruptable just declare `#define <pin_name>_ISR`.

For RP2040 the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/raspberrypi-pico-w-pinout.png).
![RPi Pico W pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/raspberrypi-pico-w-pinout.png)

## Configure communications
This is similar to the [general customization instructions](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#configure-communications)

## Configure pwm clock
PWM clock is internally set in the mcumap file and there is no need to configure it. The only thing needed is to choose the PWM pin output.

```
/Setup PWM 
#define PWM0_BIT 8	//assigns PWM0 pin 
```

## Configure analog channel
For analog pins, like in PWM the only thing you need to define is the pin. Arduino framework takes care of the rest:

```
#define ANALOG0_BIT 0
```
To make a read just do
```
uint8_t value = mcu_get_analog(ANALOG0);
```

## Configure step generator timer
All RP2040 timers are internally set in the mcumap. No need to configure.

## Configure servo pins
This is similar to the step generator timer