_**Jump to section**_
* [µCNC HAL](#µCNC-HAL)
* [The microcontroller HAL](#The-microcontroller-HAL)
   * [Pin naming conventions ](#Pin-naming-conventions )
   * [Creating the HAL for a custom MCU](#Creating-the-HAL-for-a-custom-MCU)
* [The kinematics HAL](#The-kinematics-HAL)
   * [Creating the HAL for a custom kinematics](#Creating-the-HAL-for-a-custom-kinematics)
* [The new HAL config file](#The-new-HAL-config-file)

# µCNC HAL (Hardware Abstraction Layer)
µCNC has several HAL dimansions. The first is the microcontroller HAL. It provides the abstraction layer needed to use all the core functionalities in any microcontroller/PC board. The second one is the kinematics HAL that translates how the machine converts linear actuators/steps in to cartesian space coordinates and the mechanical motions of the machines. Version 1.3.0 came with a tool HAL were you can add and configure multiple tools used in your CNC.
Apart from these 3 HAL there are a couple of modules that allow to configure encoders, PID and custom link all systems together.
In this page we will be looking at the different possibilities and configurations for all the HAL's and modules.

## The microcontroller HAL
This HAL is actually composed of two parts. The MCU and the board/kit. 
   * The MCU defines all the basic functions required by the µCNC to write and read on and from the microcontroller I/O. These functions include for example how to set or clear an output pin or read from an input pin.
   * The board contains all the definitions needed to map the µCNC internal named pins to the microcontroller physical pins.
   * From v1.2.0 on there is a general cnc_hal_config.h file that allows to connect the general purpose pins to certain modules or functionalities. This allows the user to customize µCNC for custom needs.

The way to implement/code this completely free. The only thing µCNC needs to know is that when it want's to set the step pin of motor 0 high it has to call: 
```mcu_set_output(STEP0);```

### Pin naming conventions 
µCNC sets a list of names that are used by the core functions to tell the microcontroller what to do.
These are the fixed names used internally:

#### Output pins - special
+ ```STEP#``` pin defines the step output pin that controls linear actuator driver.
   + ```STEP0 to STEP5``` are the output pins to control the step signal up to 6 independent drivers.
   + ```STEP6 and STEP7``` are the output pins used as shadow registers to drive dual drive linear actuators.
+ ```DIR#``` pin defines the dir output pin that controls the linear actuator driver.
   + ```DIR0 to DIR5``` are the output pins to control the direction signal up to 6 independent drivers
+ ```STEPPER#_ENABLE``` pin defines the enable output pin that controls the linear actuator driver.
   + ```STEPPER0_ENABLE to STEPPER5_ENABLE``` are the output pins to control the enable signal up to 6 independent drivers.

#### Input pins - special
+ ```LIMIT_#``` pin defines the input pin that controls end-stop switch detection.
   + ```LIMIT_X```, ```LIMIT_Y```, ```LIMIT_Z```, ```LIMIT_A```, ```LIMIT_B```, ```LIMIT_C```, ```LIMIT_X2```, ```LIMIT_Y2``` and ```LIMIT_Z2```.
+ ```ESTOP```, ```SAFETY_DOOR```, ```FHOLD``` and ```CS_RES``` pin defines the input pins that controls user actions and safety features.
+ ```PROBE``` pin defines the input pin used for probing and tool length detection.

#### COM pins - special
+ ```TX``` pin defines the UART port tx pin.
+ ```RX``` pin defines the UART port rx.
+ ```USB_DP``` pin defines the USB D+ port pin.
+ ```USB_DM``` pin defines the USB D- port pin.

#### Output pins - generic
+ ```PWM#``` pin defines a pwm output pin.
   + ```PWM0 to PWM15``` are the pwm output pins.
+ ```DOUT#``` pin defines a generic output pin.
   + ```DOUT0 to DOUT15``` are the generic output pins.

#### Input pins - generic
+ ```ANALOG#``` pin defines an analog input pin.
   + ```ANALOG0 to ANALOG15``` are the analog input pins.
+ ```DIN#``` pin defines a generic input pin.
   + ```DIN0 to DIN15``` are the generic input pins. Pins ```DIN0 to DIN7``` can also be configureed as ISR on change
pin.

### Creating the HAL for a custom MCU 
Before creating a custom HAL for a custom board/microcontroller the microcontroller must have the following hardware features available: 
   * An interruptable timer
   * A communication port with some sort of interrupt on data receive hardware (optional: a complete software implementation is possible but at very slow transmission rates)
   * A non volatile memory if you need to store the configuration parameter (optional: is possible to work without this feature)
   * PWM hardware IO (optional: is possible to work without this feature)
   * Input pins with interrupt on change (optional: is possible to work without this feature by using only soft pooling)

**After this 4 steps are needed:**

   **1. Implement all functions defined in the mcu.h** 
   
   All functions defined by the ```muc.h``` must be implemented. These are: 

   ```
   //gets the value of the input pin. Low (GND) returns 0 and high (VDD) returns any value other than 0. This function can be declared has a macro
   uint8_t mcu_get_input(uint8_t pin);
   ```

   ```
   //gets the value of the output pin. Low (GND) returns 0 and high (VDD) returns any value other than 0. This function can be declared has a macro
   uint8_t mcu_get_output(uint8_t pin);
   ```

   ```
   //sets the output pin (VDD). This function can be declared has a macro
   void mcu_set_output(uint8_t pin);
   ```

   ```
   //sets the output pin low (GND). This function can be declared has a macro
   void mcu_clear_output(uint8_t pin);
   ```

   ```
   //toggles the output pin value (low or high). This function can be declared has a macro
   void mcu_toggle_output(uint8_t pin);
   ```

   ```
   //runs all needed initializations. Configures inputs/outputs, pullups, interrupts, com port, etc...
   void mcu_init(void);
   ```

   ```
   //enables probe interrupt on change if available. This function can be declared has a macro
   void mcu_enable_probe_isr(void);
   ```

   ```
   //disables probe interrupt on change if available. This function can be declared has a macro
   void mcu_disable_probe_isr(void);
   ```

   ```
   //gets the analog value of an analog input pin. Returns a value from 0 to 255 (usually from GND to VDD, but depends on board config and initialization). This function can be declared has a macro
   uint8_t mcu_get_analog(uint8_t channel);
   ```

   ```
   //sets the pwm duty cycle of a pwm output pin (VDD). This function can be declared has a macro
   void mcu_set_pwm(uint8_t pwm /*PWMx*/, uint8_t value);
   ```

   ```
   //gets the pwm duty cycle of a pwm output pin (VDD). This function can be declared has a macro
   uint8_t mcu_get_pwm(uint8_t pwm/*PWMx*/);
   ```

   ```
   //indicates if the MCU is ready to send the next char over the COM port. 
   void mcu_tx_ready(void);
   ```

   ```
   //indicates if the MCU has a char in the COM port ready to be read. 
   void mcu_rx_ready(void);
   ```

   ```
   //sends a char to the communication port. This function can be declared has a macro
   void mcu_putc(char c);
   ```

   ```
   //reads a char from the communication port. This function can be declared has a macro
   char mcu_getc(void);
   ```

   ```
   //enables global interrupts. This function can be declared has a macro
   void mcu_enable_interrupts(void);
   ```

   ```
   //disables global interrupts. This function can be declared has a macro
   void mcu_disable_interrupts(void);
   ```

   ```
   //converts steps/s to a clock and prescaller value to be used to modify the timer
   void mcu_freq_to_clocks(float frequency, uint16_t* ticks, uint8_t* prescaller);
   ```

   ```
   //starts the timer interrupt at a given frequency
   void mcu_start_itp_isr(uint16_t ticks, uint8_t prescaller);
   ```

   ```
   //modifies the timer interrupt at a given frequency
   void mcu_change_itp_isr(uint16_t ticks, uint8_t prescaller);
   ```

   ```
   //stops the timer interrupt
   void mcu_stop_itp_isr(void);
   ```

   ```
   //gets the MCU running time in milliseconds.
   uint32_t mcu_millis();
   ```

   ```
   //runs all internal tasks of the MCU.
   //for the moment these are:
   // - if USB is enabled and MCU uses tinyUSB framework run tinyUSB tud_task
   // - if ENABLE_SYNC_RX is enabled check if there are any chars in the rx transmitter (or the tinyUSB buffer) and read them to the serial_rx_isr
   // - if ENABLE_SYNC_TX is enabled check if serial_tx_empty is false and run serial_tx_isr
   void mcu_dotasks(void);
   ```

   ```
   //reads a byte from the non volatile memory at a given address
   uint8_t mcu_eeprom_getc(uint16_t address);
   ```
   
   ```
   //writes a byte to the non volatile memory at a given address
   void mcu_eeprom_putc(uint16_t address, uint8_t value);
   ```

  Internally the implementation of the MCU must:
    - use a interrupt timer to call itp_step_isr() and itp_step_reset_isr() alternately (evenly spaced)
    - use a 1ms interrupt timer or RTC to generate the running time and call pid_update_isr()
    - if a hardware USART/UART is used for communications, a RX interrupt that calls serial_rx_isr(unsigned char c) with the received char
    - if a hardware USART/UART and async TX is used, an interrupt on TX empty that calls serial_tx_isr()
    - if interruptible inputs are used they appropriately call io_limits_isr(), io_controls_isr(), io_probe_isr() and encoders_isr()

   **2. Map all µCNC internal pin names to I/O pins**

   The HAL must know the I/O pin to modify when the core want's to modify STEP0 pin for example. Again...µCNC doesn't care how it's done as long has it does what it is asked...If the switch is flicked on the bulb should turn on... simple.

   **3. Add the new board and mcu libraries to µCNC**

   * The mcu to the `mcus.h` file and give it an ID. Add the needed libraries to load if the MCU is chosen in the `mcudefs.f` file. 
   * Execute the same steps above for files `boards.h` and `boarddefs.h`
   
   **4. Create the project and build**
   From this point on you just need to create a project to run the program. This can be either a `main` file and a `makefile` and build, or used an IDE to create the project.
   Then on main just call the two functions needed to run µCNC. A bare minimum main file should look like this

```
#include "cnc.h"

void main(void)
{
    //initializes all systems
    cnc_init();

    for(;;)
    {
        cnc_run();
    }

}

```

## The kinematics HAL
This HAL is manages the way the linear actuators and the 3D Cartesian space axis relate to each other. 
   * Converts the steps in to X,Y,Z,A,B,C coordinates and back.
   * Converts any X,Y,Z transformation to compensate for non perpendicular axis (un-skew) and back.
   * Defines the order of the axis movements when homing.

### Creating the HAL for a custom kinematics
   **2 steps are needed:**

   **1. Implement all functions defined in the kinematics.h**

   All functions defined by the ```kinematics.h``` must be implemented. These are: 

   ```
   /*
   	Converts from machine absolute coordinates to step position.
   	This is done after computing position relative to the active coordinate system
   */
   void kinematics_apply_inverse(float *axis, uint32_t *steps);
   ```
   
   ```
   /*
   	Converts from step position to machine absolute coordinates
   	This is done after computing position relative to the active coordinate system
   */
   void kinematics_apply_forward(uint32_t *steps, float *axis);
   ```
   
   ```
   /*
   	Executes the homing motion for the machine
   	The homing motion for each axis is defined in the motion control
   	In the kinematics home function the axis order of the homing motion and other custom motions can be defined
   */
   uint8_t kinematics_home(void);
   ```
   
   ```
   // this is currently deprecated and may be removed in next versions
   /*
   	In dual drive machines this translates which drive is locked when a particular limit switch is triggered during homing motion
   */
   void kinematics_lock_step(uint8_t limits_mask);
   ```
   
   ```
   /*
   	Applies a transformation to the position sent to planner.
   	This is applied only on normal and jog moves. Homing motions go directly to planner.
   */
   void kinematics_apply_transform(float *axis);
   ```
   
   ```
   /*
   	Applies a reverse transformation to the position returned from the planner.
   	This is applied only on normal and jog moves. Homing motions go directly to planner.
   */
   void kinematics_apply_reverse_transform(float *axis);
   ```

**2. Add the new kinematic library to µCNC**

   * Add the new kinematic to `kinematics.h` file and give it an ID. Add the needed libraries to load in the `kinematicdefs.h` file. 

Now just edit the config file to specify the kinemtics file you want to use and recompile µCNC for your board.

## The new HAL config file
This new HAL config file that is introduced in version 1.2.0 is manages the way the generic (and in some particular cases the special pins too) connect to the desired functions or modules.
For example:
   * It's possible to assign the spindle PWM and dir pins any PWM and DOUT pins
   * It's possible add a close loop PID feedback from an ANALOG input to a PWM output (for example spindle closed loop speed control)
   * It's possible to assign any encoder module to any DIN pins
   * It's possible to assign any PID module to any PWM pins

This is still the first version of this new HAL configuration and new modules may come in the feature to expand the flexibility of µCNC.