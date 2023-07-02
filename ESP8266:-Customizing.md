_µCNC for ESP8266 can be configured/customized to fit different ESP8266 powered boards other than Arduino WeMos D1_

_**Jump to section**_
* [Customizing boardmap](#Customizing-boardmap)
   * [Configure IO pin](#Configure-IO-pin)
   * [Input pin options](#Input-pin-options)
   * [Configure communications](#Configure-communications)
   * [Configure pwm clock](#Configure-pwm-clock)
   * [Configure analog channel](#Configure-analog-channel)
   * [Configure step generator timer](#Configure-step-generator-timer)
   * [Configure servo pins](#Configure-servo-pins)
   * [Configure WiFi](#Configure-WiFi)

# Customizing boardmap
µCNC for ESP8266 can be customized either using the [Web Config Tool](https://paciente8159.github.io/uCNC-config-builder/) or by manually modifing the source code files.
For the latest method most configurations and pin assigning should be done in the corresponding boardmap file inside the uCNC/src/hal/boards/esp8266/ directory and then the respective board file.

## Configure IO pin
An HAL pin need to be mapped to a physical IO pin. The way this is done is by defining the IO PORT and BIT. This must be performed for **every** used pin
Digital pins are in "PORT" D and Analog pins are in "PORT" A
This is similar to the [general customization instructions](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#configure-io-pin)

```
//set pin D2 as STEP0 (output pin) 
#define STEP0_BIT 16 // assigns STEP0 pin
#define STEP0_PORT D // assigns STEP0 port
//set pin B3 as PWM0 (pwm output pin) 
#define PWM0_BIT 2  // assigns PWM0 pin
#define PWM0_PORT D // assigns PWM0 pin
```

## Input pin options

### Weak input pull-ups
All input pins can have a weak pull-up activated to drive them high if unconnected.
This is similar to the [general customization instructions](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#weak-input-pull-ups)

### External interrupt feature
All pins all repeatedly read by a soft polling routine. But for special function pins an interrupt driven event to force a reading and respective action can be also activated. This causes the response to be immediate and not depend on the pin reading routine cycle.
For WeMos D1 mini the pin mapping can be checked [here](https://github.com/Paciente8159/uCNC/blob/master/docs/wemos-d1-mini.png).
![Arduino M0 pin mapping](https://github.com/Paciente8159/uCNC/blob/master/docs/wemos-d1-mini.png)

This is similar to the [general customization instructions](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#interrupt-on-change-feature)

## Configure communications
By default ESP8266 uses the UART0 port. It also makes available a telnet server to be able to connect via WiFi. If not configured an ESP8266 WiFi network will be available. To access the WiFi setup connect to this network then open a browser and navigate to 192.168.4.1. Configure your home network parameters there. The device will then connect to your home WiFi and you will be able to communicate with it via telnet.

## Configure pwm clock
On the ESP8266 due to the lack of periferals and timers the PWM is software generated. Besides defining the IO pins nothing else is needed. Timer1 is used for this function.

## Configure analog channel
This is not implemented yet.

## Configure step generator timer
All step and dir pins are modified inside a timer ISR (µCNC's heartbeat). In the ESP8266 only one timer Timer1 is available. It is not possible to customize the Timer used.

## Configure servo pins
This is not implemented yet.

## Configure WiFi

WiFi interface exposes the following system commands that can be used to configure and control WiFi:

```
$wifion - this enables WiFi. When this command is issued all changes made to the WiFi settings are stored.
$wifioff - this disables WiFi. When this command is issued all changes made to the WiFi settings are stored.
$wifireset - this resets all WiFi settings.
$wifisave - this saves all WiFi settings. Settings will only be in effect after disabling and enabling the WiFi.
$wifiscan - scans all available WiFi AP's.
$wifissid - gets the current defined AP SSID.
$wifissid=<ssid> - (text) sets the current defined AP SSID.
$wifipass=<pass> - (text) sets the current WiFi password.
$wifimode=<mode_number> - (number) sets the WiFi mode.  1-STA+AP, 2-STA, 3-AP
$wifiip - gets the board IP address
```