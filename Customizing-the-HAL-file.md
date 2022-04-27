**# SOME FUNCTIONALITIES ARE STILL IN CONSTRUCTION AND SHOULD NOT BE USED AS REFERENCE**

**# VERSION 1.4 CARRIES SEVERAL MODIFICATIONS THAT CHANGED THE WAY MODULES ARE CONFIGURED AND THIS PAGE HAS NOT BEEN FULLY UPDATED**

_**Jump to section**_
* [HAL Configurations](#hal-configurations)
   * [Dual drive axis](#dual-drive-axis-self-squaring)
   * [M1 conditional program stop](#m1-conditional-program-stop)
   * [µCNC Tools](#µcnc-tools)
   * [µCNC Encoder Module](#µcnc-encoder-module)
      * [Preparing your board](#preparing-your-board)
      * [Modify cnc_hal_config.h](#modify-cnc_hal_configh)
   * [µCNC PID Module](#µcnc-pid-module)
      * [Preparing your board](#preparing-your-board-1)
      * [Modify cnc_hal_config.h](#modify-cnc_hal_configh-1)

# HAL Configurations

## Dual drive axis (self-squaring)

µCNC supports up to 2 simultaneous dual drive axis. This allows to enable self squaring with machine homming if the kinematics allows it (like in cartesian machines).
As stated up to 2 axis can be enabled with this feature.
This is set by enabling the following settings in `cnc_hal_config.h`

```
//this allows dual axis mode on axis X for example
#define ENABLE_DUAL_DRIVE_AXIS
#ifdef ENABLE_DUAL_DRIVE_AXIS
//defines the first dual drive capable step output
#define DUAL_DRIVE_AXIS0 X
//#define DUAL_DRIVE_AXIS1 Y
#endif
```

For each dual drive axis the respective STEPPER pins must be configured. (STEPPER6 -> AXIS0 and STEPPER7 -> AXIS1). This must be set on each individual boardmap file.

For homing purposes the second axis limit switch may have to be configured too. For example with dual drive X you may need to configure the X2 limit switch pinout.

## M1 conditional program stop

By default M1 will behave like M0. But it is possible to define condition for the program stopping like defined in the RS274NGC standard. This condition can be any thing that evaluates to a true or false condition. It can be the state of an input or output, a threshold of an analog input, or any internal condition. This will make M1 pause if the condition is meet.
Here are a couple of examples by adding a line to `cnc_hal_config.h`:

```
//pauses the program if an M1 command is given and input DIN11 is high
#define M1_CONDITION_ASSERT (io_get_pinvalue(DIN11)!=0)
```
or
```
//pauses the program if an M1 command is given and output DOUT5 is low
#define M1_CONDITION_ASSERT (io_get_pinvalue(DOUT5)==0)
```
or
```
//pauses the program if an M1 command is given and analog input ANALOG0 is above 65
#define M1_CONDITION_ASSERT (io_get_pinvalue(ANALOG0)>65)
```
## µCNC Tools

It's possible to add multiple custom tools to µCNC by setting the need callback function code that the tool requires to execute at several points in the program. These callbacks are then pointed by a tool struct defined inside `tool.h` that has the folowing format:

```
typedef uint8_t (*tool_func)(void);
typedef void (*tool_spindle_func)(uint8_t, bool);
typedef void (*tool_coolant_func)(uint8_t);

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

Only the necessary function callbacks for the specific tool need to be defined. For example if the tool does not need to enable a coolant just define the pointer to NULL. Internally the tool module will check if the callback pointer has a valid pointer or not, before executing the code.

The best ways to understand how this works is to see how the spindle and laser tool are implemented. spindle.c has the following code:

```
//give names to the pins (easier to identify)
//this is not needed. It just provides friendly names to the PINS
#define SPINDLE_PWM PWM0
#define SPINDLE_DIR DOUT0
#define COOLANT_FLOOD DOUT1
#define COOLANT_MIST DOUT2

//this is the callback function that is called every time µCNC needs to set the speed for the spindle
//it receives a value with the speed value (0 ~ 255 - 8bit) and a bool indicating if the spinning is done forward or in reverse
void spindle1_set_speed(uint8_t value, bool invert)
{
    //check if the SPINDLE_DIR PIN is defined
    if (SPINDLE_DIR > 0)
    {
        //sets or clears the pin output to invert or not the spindle rotation
        if (!invert)
        {
            mcu_clear_output(SPINDLE_DIR);
        }
        else
        {
            mcu_set_output(SPINDLE_DIR);
        }
    }

    //check if the SPINDLE_PWM PIN is defined
    if (SPINDLE_PWM > 0)
    {
        //sets the new PWM value that controls RPM
        mcu_set_pwm(SPINDLE_PWM, value);
    }

}

//set coolant callback
void spindle1_set_coolant(uint8_t value)
{
    //easy macro
    SET_COOLANT(COOLANT_FLOOD, COOLANT_MIST, value);
}

//returns the spindle current programmed speed callback
uint8_t spindle1_get_speed(void)
{
    return mcu_get_pwm(SPINDLE_PWM);
}

//defines a tool in ROM memory (read only)
//assignes the callbacks to the right pointers
//when needed µCNC will call the callback and check if it's pointing to a function or not, and if it is calls it.
//only the necessary callbacks will be called
//by default 
const tool_t __rom__ spindle1 = {
    .startup_code = NULL,
    .shutdown_code = NULL,
    .set_speed = &spindle1_set_speed,
    .set_coolant = &spindle1_set_coolant,
    .get_speed = &spindle1_get_speed,
    .pid_controller = NULL};
```

By default there are some functions are already executed by µCNC on tool loading/unloading (like setting the tool speed to 0 and turning coolant off before unloading) so there is no need to include that in a shutdown callback function. Only if you need to do some specific action, then you'll need to add custom startup/shutdown code. The laser tool is an example of that. `laser.c` has the following code:

```
//give names to the pins (easier to identify)
#define LASER_PWM PWM0
#define COOLANT_FLOOD DOUT1

void laser1_startup_code(void)
{
    //forces laser mode (settings) to be enabled (it stores the previous value that will be restored on tool unload)
    //laser mode enables M4 command to make PWM output vary according to the travelled speed
    //this has the same effect has sending $32=1 but without the need of the Grbl command and EEPROM storing of the setting
    previous_lase_mode = g_settings.laser_mode;
    g_settings.laser_mode = 1;
}

void laser1_shutdown_code(void)
{
    //restore the previous laser mode (settings)
    g_settings.laser_mode = previous_lase_mode;
}

void laser1_set_speed(uint8_t value, bool invert)
{
    //check if the LASER_PWM PIN is defined
    if (LASER_PWM > 0)
    {
        mcu_set_pwm(LASER_PWM, value);
    }
}

//gets the programmed PWM value for the laser power control
uint8_t laser1_get_speed(void)
{
    return mcu_get_pwm(LASER_PWM);
}

//defines the laser tool
const tool_t __rom__ laser1 = {
    .startup_code = &laser1_startup_code,
    .shutdown_code = &laser1_shutdown_code,
    .set_speed = &laser1_set_speed,
    .set_coolant = NULL,
    .get_speed = &laser1_get_speed,
    .pid_controller = NULL};
```

After defining tools the only thing left is to integrate them in the "Tool changer" array. This Tool array is defined inside `cnc_hal_config.h`

Each tool is included by adding 2 lines of code. One to tell the compiler the tool exists and is defined someware in the source code (the linker will later figure out the details and associate the compiled files with the tool callback functions). The other one is to tell the tool module the slot (of 16 available) the tool occupies:

For the spindle we have:

```
//this tells the compiler there is a module with a tool_t called spindle1 defined somewhere in the code (in our case is spindle.c)
extern const tool_t __rom__ spindle1;
//assigns spindle1 tool to slot 1. This means that if we do an M6 T1 command spindle1 will be loaded.
#define TOOL1 spindle1
```

## µCNC Encoder module

The encoder module is the simplest of the available modules. It can work as an directional encoder or a simple counter. It supports up two 8 encoders/counters. Each encoder is defined by PULSE pin and a DIR pin.

### Preparing your board
First you must make sure you have available pins on your board and they are configured properly. For each encoder you will need at least an ISR capable DIN pin (PIN0-7) and a directional PIN (preferably a non ISR pin line DIN8-15) if the encoder needs to work has a directional encoder.
Go to your board file and map the pins you need. To configure your boardmap file read the [customization page](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing) page. Depending on your board/MCU specific definitions may be needed.

### Modify cnc_hal_config.h
To define 1 encoder open `cnc_hal_config.h` first set the number of encoders to 1.

`#define ENCODERS 1`

This will enable `ENC0`. If you set `ENCODERS` to 2 you will enable `ENC0` and `ENC1`, and so on.
Next you need to set the PULSE and DIR pins by connecting them to a pair of DIN pins in the HAL.

_Note: PULSE pin should be connected to a ISR capable DIN(0-7) pin and the ISR must be active for that pin_

_Note2: DIR pin should be connected to a non ISR capable DIN(8-16) pin_

_Note3: Both pins must be defined in the respective boardmap for your board file_

Let's say you defined and ISR input pin with the name DIN7 and a non ISR input pin DIN 10. To assign them to them to encoder 0 insert the following lines

```
#define ENC0_PULSE DIN7
#define ENC0_DIR DIN10
```

That's it. Every time PULSE pin rises from low-high it will trigger the ISR and count up or down depending on the input value of the DIR pin.
If this encoder keeping track of the STEPx motors that move the machine there is only one configuration to add. That is to link the encoder to the respective STEPx. Let's say ENC0 (encoder 0) keeps track of STEP1 position. Then add this line:

```
#define STEP1_ENCODER ENC0
```
This is needed so that the correspondent encoder is also reset along with the interpolator variable (for example during homing motions).

If you only need a direction independent counter you just need the ISR capable pin. You can assign both PULSE and DIR pins to the same board pin like this.

```
#define ENC0_PULSE DIN7
#define ENC0_DIR DIN7
```

This will make use of the encoder to count always in the same direction.

## µCNC PID module

**UNDER DEVELOPMENT**

The PID module works by setting a definition for the DELTA (difference error between the expected value and the current value of the given PID system), the OUTPUT code to execute that receives a value (9bit- -255 to 255) to adjust the respective the system output and the STOP code that is executed if any failsafe detection triggers the machine to stop.

It supports up two 7 (of 8) PID controllers. When enabling PID controllers PID0 is always hardwired to the current tool PID callback. Each PID runs every log2(Total number of PID controllers)/1000 milliseconds `PID_SAMP_FREQ`. Lower sampling frequencies can be defined also with a FREQ_DIV definition for each PID controller that can range from 1 (default value) to `PID_SAMP_FREQ` milliseconds (that is the same as a sample rate of 1Hz).

Both PID OUTPUT, STOP and DELTA can be defined has a variable or function depending on the needs.

### Preparing your board
First you must make sure you have available pins on your board and they are configured properly for your setup (PWM, ANALOG, INPUTS, or even other modules like the encoder module).

### Modify cnc_hal_config.h
To define 1 PID controller open `cnc_hal_config.h` first set the number of PID controllers to 1.

`#define PID_CONTROLLERS 1`

This will enable `PID0`. **Remember `PID0` is hardwired to the tool PID callback**. If you set `PID_CONTROLLERS` to 2 you will enable `PID0` and `PID1`, and so on. To effectively use additional PID controllers a `PID_CONTROLLERS` with a value of 2 or more must be set.
This will also enable Kp, Kd and Ki settings. For `PID0` they will be available via commands `$200`, `$201` and `$202`. For `ENC1` `$210`, `$211` and `$212`, and so on.
Next you need to set the DELTA, OUTPUT and STOP to each PID controller in the HAL.

Let's look at some examples:

Example 1: A spindle PWM output (PWM0) with a closed loop feedback read from and ANALOG input (ANALOG0)

```
//compares the read spindle value to the programmed value
#define PID1_DELTA (io_get_analog(0) - itp_get_rt_spindle_pwm())

//readjusts the output value of the PWM with the PID adjust value (limited between 0 a 255)
#define PID1_OUTPUT(X) (io_set_pwm(PWM0, CLAMP(io_get_pwm(PWM0) + X, 0, 255));

//stops the spindle
#define PID1_STOP() (io_set_pwm(PWM0, 0));

//if not defined PID0_FREQ_DIV will be defined as 1 by default
//this will make the PID run every 5/PID_SAMP_FREQ seconds
#define PID1_FREQ_DIV 5
```

Example 2: A spindle PWM output (PWM0) with a closed loop feedback read from and encoder counter (ENC0)

```
//compares the read spindle rpm detected with ENC0 to the programmed value
//this the way to define a multiline macro (like a block of code)
#define PID1_DELTA ({ \
    /* get's de encoder count absolute value and multiplies by 125Hz to convert to RPM*/ \
    float rpm = (float)ABS(encoder_get_pos(0) * PID_SAMP_FREQ); \
    /* resets the ENC0*/ \
    encoder_reset_pos(0); \
    /* returns the error between the actual RPM and the programmed RPM*/ \
    (rpm - itp_get_rt_spindle()); \
})

//readjusts the output value of the PWM with the PID adjust value (limited between 0 a 255)
#define PID1_OUTPUT(X) (io_set_pwm(PWM0, CLAMP(io_get_pwm(PWM0) + X, 0, 255));

//stops the spindle
#define PID1_STOP() (io_set_pwm(PWM0, 0));
```

Example 3: STEP0 is not a stepper but a servo motor with encoder. The motor is controlled by 2 PWM (PWM0-foward and PWM1-backward) and a closed loop feedback read from and encoder position (ENC0) sampling @ 125Hz.

```
//compares the actual servo position with STEP0 position from the interpolator
#define PID1_DELTA (encoder_get_pos(0) - itp_get_rt_position_index(0))

//readjusts the output value of the servo motor
//this is the way to define a multiline macro
#define PID1_OUTPUT(X) ({\
    if(X > 0) {io_set_pwm(PWM0, (uint8_t)X);io_set_pwm(PWM1, 0);/*moves forward*/} \
    else if(X < 0) {io_set_pwm(PWM0, 0);io_set_pwm(PWM1, ((uint8_t)-X));/*moves backward*/} \
    else {io_set_pwm(PWM0, 0);io_set_pwm(PWM1, 0);/*breaks*/} \
});

//stops the spindle
#define PID1_STOP() ({io_set_output(DOUT0, false);io_set_pwm(PWM0, 0);/*breaks*/});
```

Example 4: STEP0 is not a stepper but a servo motor with encoder. The motor is controlled by 1 PWM (PWM0) a DIR (DOUT0) and a closed loop feedback read from and encoder position (ENC0).

```
//compares the actual servo position with STEP0 position from the interpolator
#define PID2_DELTA (encoder_get_pos(0) - itp_get_rt_position_index(0))

//readjusts the output value of the servo motor
//this is the way to define a multiline macro
#define PID2_OUTPUT(X) ({\
    if(X > 0) {io_set_output(DOUT0, false); io_set_pwm(PWM0, (uint8_t)X);/*moves forward*/} \
    else if(X < 0) {io_set_output(DOUT0, true);io_set_pwm(PWM0, (uint8_t)(255-X));/*moves backward*/} \
    else {io_set_output(DOUT0, false);io_set_pwm(PWM0, 0);/*breaks*/} \
});

//stops the spindle
#define PID1_STOP() ({io_set_output(DOUT0, false);io_set_pwm(PWM0, 0);/*breaks*/});
```
