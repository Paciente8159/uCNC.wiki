_**Jump to section**_
* [µCNC HAL](#µCNC-HAL)
* [The microcontroller HAL](#The-microcontroller-HAL)
* [The kinematics HAL](#the-kinematics-HAL)
* [The new HAL config file](#The-new-hal-config-file)
* [The new Tool HAL](#the-new-tool-hal)

# UPDATED VERSION
To make it easier to maintain the relevant information about some parts of the system are kept inside the source code, in several README files across the project.
The latest version of this information is located [here](https://github.com/Paciente8159/uCNC/tree/master/uCNC/src/hal/mcus#readme).

The information bellow might not be up to date:

# µCNC HAL (Hardware Abstraction Layer)
µCNC has several HAL dimensions. The first is the microcontroller HAL. It provides the abstraction layer needed to use all the core functionalities in any microcontroller/PC board. The second one is the kinematics HAL that translates how the machine converts linear actuators/steps in to cartesian space coordinates and the mechanical motions of the machines. Version 1.3.0 came with a tool HAL were you can add and configure multiple tools used in your CNC.
Apart from these 3 HAL there are a couple of modules that allow to configure encoders, PID and custom link all systems together.
In this page we will be looking at the different possibilities and configurations for all the HAL's and modules.

## The microcontroller HAL
For the updated microcontroller HAL [go here](https://github.com/Paciente8159/uCNC/tree/master/uCNC/src/hal/mcus#readme)

## The kinematics HAL
For the updated kinematics HAL [go here](https://github.com/Paciente8159/uCNC/blob/master/uCNC/src/hal/kinematics/README.md)

## The new HAL config file
This new HAL config file that was introduced in version 1.2.0 is manages the way the generic (and in some particular cases the special pins too) connect to the desired functions or modules.
For example:
   * It's possible to assign the spindle PWM and dir pins any PWM and DOUT pins
   * It's possible add a close loop PID feedback from an ANALOG input to a PWM output (for example spindle closed loop speed control)
   * It's possible to assign any encoder module to any DIN pins
   * It's possible to assign any PID module to any PWM pins

Some examples exist inside the `cnc_hal_config.h` file of possible configurations. These may change in a near future since this is still a feature in development:
```
/**
 * To use the PID controller 2 definitions are needed
 * PIDx_DELTA() -> sets the function that gets the error between the setpoint and the current value for x PID controller
 * PIDx_OUTPUT(X) -> sets the output after calculating the PID corrected value for x PID controller
 * 
 * For example
 * 
 * #define PID0_DELTA() (my_setpoint - mcu_get_analog(ANA0))
 * #define PID0_OUTPUT(X) (mcu_set_pwm(PWM0, X))
 * 
 * An optional configuration is the sampling rate of the PID update. By default the sampling rate is 125Hz.
 * To reduce the sampling rate a 125/PIDx_FREQ_DIV can be defined between 1 (125Hz) and 250 (0.5Hz)
 * 
 * */
	//here is an example on how to add an PID controller to the spindle
	//this exemple assumes that the spindle speed is feedback via an analog pin
	//reference to io_get_spindle defined in io_control
	// 	extern uint8_t io_get_spindle(void);
	// #define SPINDLE_SPEED ANALOG0
	// #define PID0_DELTA() (io_get_spindle() - mcu_get_analog(SPINDLE_SPEED))
	// #define PID0_OUTPUT(X) (mcu_set_pwm(SPINDLE_PWM, X))
	// //optional
	// #define PID0_FREQ_DIV 50

	/**
 * To use the encoder counter 2 definitions are needed
 * ENC0_PULSE -> must be set to an input PIN with interrupt on change enabled capabilities
 * ENC0_DIR -> a regular input PIN that detects the direction of the encoding step
 * */
	//#define ENC0_PULSE DIN0
	//#define ENC0_DIR DIN8
```

## The new Tool HAL
This new HAL feature allows was introduced in version 1.3.0 and allows to add multiple tools to the µCNC. Tools can then be changed via M6 T<tool number> code.

Each tool is hard coded in to the firmware but can be customized to fit the needs.
A tool is nothing more then a variable of type tool_t.
tool_t is a struct that contains a set of function pointers that run the necessary code at several stages of the program.
These are:

```
        typedef struct
	{
		tool_func startup_code; /*runs any custom code after the tool is loaded*/
		tool_func shutdown_code; /*runs any custom code before the tool is unloaded*/
		tool_spindle_func set_speed; /*sets the speed/power of the tool*/
		tool_coolant_func set_coolant; /*enables/disables the coolant*/
		tool_func get_speed; /*gets the tool speed/power*/
		tool_func pid_controller; /*runs de PID update code needed to keep the tool at the desired speed/power*/
	} tool_t;
```

Since these are function pointers not all functions need to be set by pointing them to 0 or NULL.
Take a look at both tools that are inside the µCNC project to get an idea of what you can do.

After creating the tools you must add them to the `cnc_hal_config.h` file. Up to 16 tools are supported. This is the code for loading the 2 existing tools inside µCNC:
```
//declare the tool to be used
extern const tool_t __rom__ spindle1;
extern const tool_t __rom__ laser1;

//assign the tools from 1 to 16
#define TOOL1 spindle1
#define TOOL2 laser1
```
This is still the first version of this new HAL configuration and new modules may come in the feature to expand the flexibility of µCNC.