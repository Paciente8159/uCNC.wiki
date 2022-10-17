_**Jump to section**_
* [µCNC HAL](#µCNC-HAL)
* [The microcontroller HAL](#The-microcontroller-HAL)
   * [Pin naming conventions ](#Pin-naming-conventions )
   * [Creating the HAL for a custom MCU](#Creating-the-HAL-for-a-custom-MCU)
* [The kinematics HAL](#The-kinematics-HAL)
   * [Creating the HAL for a custom kinematics](#Creating-the-HAL-for-a-custom-kinematics)
* [The new HAL config file](#The-new-HAL-config-file)
* [The new Tool HAL](#The-new-Tool-HAL)

# µCNC HAL (Hardware Abstraction Layer)
µCNC has several HAL dimensions. The first is the microcontroller HAL. It provides the abstraction layer needed to use all the core functionalities in any microcontroller/PC board. The second one is the kinematics HAL that translates how the machine converts linear actuators/steps in to cartesian space coordinates and the mechanical motions of the machines. Version 1.3.0 came with a tool HAL were you can add and configure multiple tools used in your CNC.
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
+ ```SERVO#``` pin defines the servo signal output pin that controls common servo motors (1-2ms tON with 20ms period).
   + ```SERVO0 to SERVO7``` are the the servo signal output pins with up to 8 independent servos.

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
   + ```DIN0 to DIN15``` are the generic input pins. Pins ```DIN0 to DIN7``` can also be have ISR on change option enabled. In conjunction with ```DIN8 to DIN15``` they can form a pair for the encoder module.

These pins also obey a numbering system to make them transversal between boards and MCU as mapped in the table bellow:

**WARNING** This map only applies to version 1.4.3 or newer. Earlier versions 1.4.x were missing some output pins and the output indexes were offset from the current version.
For pin mapping up to 1.3.8 check the other table after this one.

| Pin number | Alias | Pin name |
| --- | --- | --- |
| 0 | DIO0 | STEP0 |
| 1 | DIO1 | STEP1 |
| 2 | DIO2 | STEP2 |
| 3 | DIO3 | STEP3 |
| 4 | DIO4 | STEP4 |
| 5 | DIO5 | STEP5 |
| 6 | DIO6 | STEP6 |
| 7 | DIO7 | STEP7 |
| 8 | DIO8 | DIR0 |
| 9 | DIO9 | DIR1 |
| 10 | DIO10 | DIR2 |
| 11 | DIO11 | DIR3 |
| 12 | DIO12 | DIR4 |
| 13 | DIO13 | DIR5 |
| 14 | DIO14 | DIR6 |
| 15 | DIO15 | DIR7 |
| 16 | DIO16 | STEP0_EN |
| 17 | DIO17 | STEP1_EN |
| 18 | DIO18 | STEP2_EN |
| 19 | DIO19 | STEP3_EN |
| 20 | DIO20 | STEP4_EN |
| 21 | DIO21 | STEP5_EN |
| 22 | DIO22 | STEP6_EN |
| 23 | DIO23 | STEP7_EN |
| 24 | DIO24 | PWM0 |
| 25 | DIO25 | PWM1 |
| 26 | DIO26 | PWM2 |
| 27 | DIO27 | PWM3 |
| 28 | DIO28 | PWM4 |
| 29 | DIO29 | PWM5 |
| 30 | DIO30 | PWM6 |
| 31 | DIO31 | PWM7 |
| 32 | DIO32 | PWM8 |
| 33 | DIO33 | PWM9 |
| 34 | DIO34 | PWM10 |
| 35 | DIO35 | PWM11 |
| 36 | DIO36 | PWM12 |
| 37 | DIO37 | PWM13 |
| 38 | DIO38 | PWM14 |
| 39 | DIO39 | PWM15 |
| 40 | DIO40 | SERVO0 |
| 41 | DIO41 | SERVO1 |
| 42 | DIO42 | SERVO2 |
| 43 | DIO43 | SERVO3 |
| 44 | DIO44 | SERVO4 |
| 45 | DIO45 | SERVO5 |
| 46 | DIO46 | DOUT0 |
| 47 | DIO47 | DOUT1 |
| 48 | DIO48 | DOUT2 |
| 49 | DIO49 | DOUT3 |
| 50 | DIO50 | DOUT4 |
| 51 | DIO51 | DOUT5 |
| 52 | DIO52 | DOUT6 |
| 53 | DIO53 | DOUT7 |
| 54 | DIO54 | DOUT8 |
| 55 | DIO55 | DOUT9 |
| 56 | DIO56 | DOUT10 |
| 57 | DIO57 | DOUT11 |
| 58 | DIO58 | DOUT12 |
| 59 | DIO59 | DOUT13 |
| 60 | DIO60 | DOUT14 |
| 61 | DIO61 | DOUT15 |
| 62 | DIO62 | DOUT16 |
| 63 | DIO63 | DOUT17 |
| 64 | DIO64 | DOUT18 |
| 65 | DIO65 | DOUT19 |
| 66 | DIO66 | DOUT20 |
| 67 | DIO67 | DOUT21 |
| 68 | DIO68 | DOUT22 |
| 69 | DIO69 | DOUT23 |
| 70 | DIO70 | DOUT24 |
| 71 | DIO71 | DOUT25 |
| 72 | DIO72 | DOUT26 |
| 73 | DIO73 | DOUT27 |
| 74 | DIO74 | DOUT28 |
| 75 | DIO75 | DOUT29 |
| 76 | DIO76 | DOUT30 |
| 77 | DIO77 | DOUT31 |
| 100 | DIO100 | LIMIT_X |
| 101 | DIO101 | LIMIT_Y |
| 102 | DIO102 | LIMIT_Z |
| 103 | DIO103 | LIMIT_X2 |
| 104 | DIO104 | LIMIT_Y2 |
| 105 | DIO105 | LIMIT_Z2 |
| 106 | DIO106 | LIMIT_A |
| 107 | DIO107 | LIMIT_B |
| 108 | DIO108 | LIMIT_C |
| 109 | DIO109 | PROBE |
| 110 | DIO110 | ESTOP |
| 111 | DIO111 | SAFETY_DOOR |
| 112 | DIO112 | FHOLD |
| 113 | DIO113 | CS_RES |
| 114 | DIO114 | ANALOG0 |
| 115 | DIO115 | ANALOG1 |
| 116 | DIO116 | ANALOG2 |
| 117 | DIO117 | ANALOG3 |
| 118 | DIO118 | ANALOG4 |
| 119 | DIO119 | ANALOG5 |
| 120 | DIO120 | ANALOG6 |
| 121 | DIO121 | ANALOG7 |
| 122 | DIO122 | ANALOG8 |
| 123 | DIO123 | ANALOG9 |
| 124 | DIO124 | ANALOG10 |
| 125 | DIO125 | ANALOG11 |
| 126 | DIO126 | ANALOG12 |
| 127 | DIO127 | ANALOG13 |
| 128 | DIO128 | ANALOG14 |
| 129 | DIO129 | ANALOG15 |
| 130 | DIO130 | DIN0 |
| 131 | DIO131 | DIN1 |
| 132 | DIO132 | DIN2 |
| 133 | DIO133 | DIN3 |
| 134 | DIO134 | DIN4 |
| 135 | DIO135 | DIN5 |
| 136 | DIO136 | DIN6 |
| 137 | DIO137 | DIN7 |
| 138 | DIO138 | DIN8 |
| 139 | DIO139 | DIN9 |
| 140 | DIO140 | DIN10 |
| 141 | DIO141 | DIN11 |
| 142 | DIO142 | DIN12 |
| 143 | DIO143 | DIN13 |
| 144 | DIO144 | DIN14 |
| 145 | DIO145 | DIN15 |
| 146 | DIO146 | DIN16 |
| 147 | DIO147 | DIN17 |
| 148 | DIO148 | DIN18 |
| 149 | DIO149 | DIN19 |
| 150 | DIO150 | DIN20 |
| 151 | DIO151 | DIN21 |
| 152 | DIO152 | DIN22 |
| 153 | DIO153 | DIN23 |
| 154 | DIO154 | DIN24 |
| 155 | DIO155 | DIN25 |
| 156 | DIO156 | DIN26 |
| 157 | DIO157 | DIN27 |
| 158 | DIO158 | DIN28 |
| 159 | DIO159 | DIN29 |
| 160 | DIO160 | DIN30 |
| 161 | DIO161 | DIN31 |
| 200 | DIO200 | TX |
| 201 | DIO201 | RX |
| 202 | DIO202 | USB_DM |
| 203 | DIO203 | USB_DP |
| 204 | DIO204 | SPI_CLK |
| 205 | DIO205 | SPI_SDI |
| 206 | DIO206 | SPI_SDO |

The pin mapping up to version 1.3.8 was this

| Pin number | Alias | Pin name |
| --- | --- | --- |
| 0 | DIO0 | STEP0 |
| 1 | DIO1 | STEP1 |
| 2 | DIO2 | STEP2 |
| 3 | DIO3 | STEP3 |
| 4 | DIO4 | STEP4 |
| 5 | DIO5 | STEP5 |
| 6 | DIO6 | STEP6 |
| 7 | DIO7 | STEP7 |
| 8 | DIO8 | DIR0 |
| 9 | DIO9 | DIR1 |
| 10 | DIO10 | DIR2 |
| 11 | DIO11 | DIR3 |
| 12 | DIO12 | DIR4 |
| 13 | DIO13 | DIR5 |
| 14 | DIO14 | STEP0_EN |
| 15 | DIO15 | STEP1_EN |
| 16 | DIO16 | STEP2_EN |
| 17 | DIO17 | STEP3_EN |
| 18 | DIO18 | STEP4_EN |
| 19 | DIO19 | STEP5_EN |
| 20 | DIO20 | PWM0 |
| 21 | DIO21 | PWM1 |
| 22 | DIO22 | PWM2 |
| 23 | DIO23 | PWM3 |
| 24 | DIO24 | PWM4 |
| 25 | DIO25 | PWM5 |
| 26 | DIO26 | PWM6 |
| 27 | DIO27 | PWM7 |
| 28 | DIO28 | PWM8 |
| 29 | DIO29 | PWM9 |
| 30 | DIO30 | PWM10 |
| 31 | DIO31 | PWM11 |
| 32 | DIO32 | PWM12 |
| 33 | DIO33 | PWM13 |
| 34 | DIO34 | PWM14 |
| 35 | DIO35 | PWM15 |
| 36 | DIO36 | DOUT0 |
| 37 | DIO37 | DOUT1 |
| 38 | DIO38 | DOUT2 |
| 39 | DIO39 | DOUT3 |
| 40 | DIO40 | DOUT4 |
| 41 | DIO41 | DOUT5 |
| 42 | DIO42 | DOUT6 |
| 43 | DIO43 | DOUT7 |
| 44 | DIO44 | DOUT8 |
| 45 | DIO45 | DOUT9 |
| 46 | DIO46 | DOUT10 |
| 47 | DIO47 | DOUT11 |
| 48 | DIO48 | DOUT12 |
| 49 | DIO49 | DOUT13 |
| 50 | DIO50 | DOUT14 |
| 51 | DIO51 | DOUT15 |
| 52 | DIO52 | LIMIT_X |
| 53 | DIO53 | LIMIT_Y |
| 54 | DIO54 | LIMIT_Z |
| 55 | DIO55 | LIMIT_X2 |
| 56 | DIO56 | LIMIT_Y2 |
| 57 | DIO57 | LIMIT_Z2 |
| 58 | DIO58 | LIMIT_A |
| 59 | DIO59 | LIMIT_B |
| 60 | DIO60 | LIMIT_C |
| 61 | DIO61 | PROBE |
| 62 | DIO62 | ESTOP |
| 63 | DIO63 | SAFETY_DOOR |
| 64 | DIO64 | FHOLD |
| 65 | DIO65 | CS_RES |
| 66 | DIO66 | ANALOG0 |
| 67 | DIO67 | ANALOG1 |
| 68 | DIO68 | ANALOG2 |
| 69 | DIO69 | ANALOG3 |
| 70 | DIO70 | ANALOG4 |
| 71 | DIO71 | ANALOG5 |
| 72 | DIO72 | ANALOG6 |
| 73 | DIO73 | ANALOG7 |
| 74 | DIO74 | ANALOG8 |
| 75 | DIO75 | ANALOG9 |
| 76 | DIO76 | ANALOG10 |
| 77 | DIO77 | ANALOG11 |
| 78 | DIO78 | ANALOG12 |
| 79 | DIO79 | ANALOG13 |
| 80 | DIO80 | ANALOG14 |
| 81 | DIO81 | ANALOG15 |
| 82 | DIO82 | DIN0 |
| 83 | DIO83 | DIN1 |
| 84 | DIO84 | DIN2 |
| 85 | DIO85 | DIN3 |
| 86 | DIO86 | DIN4 |
| 87 | DIO87 | DIN5 |
| 88 | DIO88 | DIN6 |
| 89 | DIO89 | DIN7 |
| 90 | DIO90 | DIN8 |
| 91 | DIO91 | DIN9 |
| 92 | DIO92 | DIN10 |
| 93 | DIO93 | DIN11 |
| 94 | DIO94 | DIN12 |
| 95 | DIO95 | DIN13 |
| 96 | DIO96 | DIN14 |
| 97 | DIO97 | DIN15 |
| 98 | DIO98 | TX |
| 99 | DIO99 | RX |
| 100 | DIO100 | USB_DM |
| 101 | DIO101 | USB_DP |

### Creating the HAL for a custom MCU 
Before creating a custom HAL for a custom board/microcontroller the microcontroller must have the following hardware features available: 
   * At least 2 interrupt able timers
   * A communication port with some sort of interrupt on data receive hardware (optional: a complete software implementation is possible but at very slow transmission rates)
   * A non volatile memory if you need to store the configuration parameter (optional: is possible to work without this feature)
   * PWM hardware IO (optional: is possible to work without this feature)
   * Input pins with interrupt on change (the interrupt on change is optional: is possible to work without this feature by using only soft pooling but some features may not be available)
   * Input pins with ADC (optional: is possible to work without this feature but some feature may not be available)

**After this 4 steps are needed:**

   **1. Implement all functions defined in the mcu.h** 
   
   All functions defined by the ```muc.h``` must be implemented. These are: 

   ```
#ifndef MCU_CALLBACK
#define MCU_CALLBACK
#endif

#ifndef MCU_TX_CALLBACK
#define MCU_TX_CALLBACK MCU_CALLBACK
#endif

#ifndef MCU_RX_CALLBACK
#define MCU_RX_CALLBACK MCU_CALLBACK
#endif

#ifndef MCU_IO_CALLBACK
#define MCU_IO_CALLBACK MCU_CALLBACK
#endif

	// the extern is not necessary
	// this explicit declaration just serves to reeinforce the idea that these callbacks are implemented on other µCNC core code translation units
	// these callbacks provide a transparent way for the mcu to call them when the ISR/IRQ is triggered

	MCU_CALLBACK void mcu_step_cb(void);
	MCU_CALLBACK void mcu_step_reset_cb(void);
	MCU_RX_CALLBACK void mcu_com_rx_cb(unsigned char c);
	MCU_TX_CALLBACK void mcu_com_tx_cb();
	MCU_CALLBACK void mcu_rtc_cb(uint32_t millis);
	MCU_IO_CALLBACK void mcu_controls_changed_cb(void);
	MCU_IO_CALLBACK void mcu_limits_changed_cb(void);
	MCU_IO_CALLBACK void mcu_probe_changed_cb(void);
	MCU_IO_CALLBACK void mcu_inputs_changed_cb(void);

/*IO functions*/

/**
 * config a pin in input mode
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_config_input
	void mcu_config_input(uint8_t pin);
#endif

/**
 * config a pin in output mode
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_config_output
	void mcu_config_output(uint8_t pin);
#endif

/**
 * get the value of a digital input pin
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_get_input
	uint8_t mcu_get_input(uint8_t pin);
#endif

/**
 * gets the value of a digital output pin
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_get_output
	uint8_t mcu_get_output(uint8_t pin);
#endif

/**
 * sets the value of a digital output pin to logical 1
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_set_output
	void mcu_set_output(uint8_t pin);
#endif

/**
 * sets the value of a digital output pin to logical 0
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_clear_output
	void mcu_clear_output(uint8_t pin);
#endif

/**
 * toggles the value of a digital output pin
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_toggle_output
	void mcu_toggle_output(uint8_t pin);
#endif

	/**
	 *
	 * This is used has by the generic mcu functions has generic (overridable) IO initializer
	 *
	 * */
	void mcu_io_init(void);

	/**
	 * initializes the mcu
	 * this function needs to:
	 *   - configure all IO pins (digital IO, PWM, Analog, etc...)
	 *   - configure all interrupts
	 *   - configure uart or usb
	 *   - start the internal RTC
	 * */
	void mcu_init(void);

/**
 * enables the pin probe mcu isr on change
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_enable_probe_isr
	void mcu_enable_probe_isr(void);
#endif

/**
 * disables the pin probe mcu isr on change
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_disable_probe_isr
	void mcu_disable_probe_isr(void);
#endif

/**
 * gets the voltage value of a built-in ADC pin
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_get_analog
	uint8_t mcu_get_analog(uint8_t channel);
#endif

/**
 * configs the pwm pin and output frequency
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_config_pwm
	void mcu_config_pwm(uint8_t pin, uint16_t freq);
#endif

/**
 * sets the pwm value of a built-in pwm pin
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_set_pwm
	void mcu_set_pwm(uint8_t pwm, uint8_t value);
#endif

/**
 * gets the configured pwm value of a built-in pwm pin
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_get_pwm
	uint8_t mcu_get_pwm(uint8_t pwm);
#endif

/**
 * sets the pwm for a servo (50Hz with tON between 1~2ms)
 * can be defined either as a function or a macro call
 * */
#define SERVO0_UCNC_INTERNAL_PIN 40
#ifndef mcu_set_servo
	void mcu_set_servo(uint8_t servo, uint8_t value);
#endif

/**
 * gets the pwm for a servo (50Hz with tON between 1~2ms)
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_get_servo
	uint8_t mcu_get_servo(uint8_t servo);
#endif

/**
 * checks if the serial hardware of the MCU is ready do send the next char
 * */
#ifndef mcu_tx_ready
	bool mcu_tx_ready(void); // Start async send
#endif

/**
 * checks if the serial hardware of the MCU has a new char ready to be read
 * */
#ifndef mcu_rx_ready
	bool mcu_rx_ready(void); // Stop async send
#endif

/**
 * sends a char either via uart (hardware, software or USB virtual COM port)
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_putc
	void mcu_putc(char c);
#endif

/**
 * gets a char either via uart (hardware, software or USB virtual COM port)
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_getc
	char mcu_getc(void);
#endif

// ISR
/**
 * enables global interrupts on the MCU
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_enable_global_isr
	void mcu_enable_global_isr(void);
#endif

/**
 * disables global interrupts on the MCU
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_disable_global_isr
	void mcu_disable_global_isr(void);
#endif

/**
 * gets global interrupts state on the MCU
 * can be defined either as a function or a macro call
 * */
#ifndef mcu_get_global_isr
	bool mcu_get_global_isr(void);
#endif

	// Step interpolator
	/**
	 * convert step rate to clock cycles
	 * */
	void mcu_freq_to_clocks(float frequency, uint16_t *ticks, uint16_t *prescaller);

	/**
	 * starts the timer interrupt that generates the step pulses for the interpolator
	 * */
	void mcu_start_itp_isr(uint16_t ticks, uint16_t prescaller);

	/**
	 * changes the step rate of the timer interrupt that generates the step pulses for the interpolator
	 * */
	void mcu_change_itp_isr(uint16_t ticks, uint16_t prescaller);

	/**
	 * stops the timer interrupt that generates the step pulses for the interpolator
	 * */
	void mcu_stop_itp_isr(void);

	/**
	 * gets the MCU running time in milliseconds.
	 * the time counting is controled by the internal RTC
	 * */
	uint32_t mcu_millis();

        /**
	 * one instruction cycle delay
	 * */
#ifndef mcu_nop
#define mcu_nop() asm volatile("nop\n\t")
#endif

        /**
	 * this allows to create and tune a cycle loop delay for each MCU
	 * this can be done either by using a generic c function that is tuned by 3 parameters MCU_CLOCKS_PER_CYCLE, MCU_CYCLES_PER_LOOP and MCU_CYCLES_PER_LOOP_OVERHEAD
	 * or can be completely customized for each MCU
	 * for example AVR uses this generic implementation, STM32 uses a custom implementation
	 * */
 
#ifndef mcu_delay_cycles
// set per MCU
#ifndef MCU_CLOCKS_PER_CYCLE
#error "MCU_CLOCKS_PER_CYCLE not defined for this MCU"
#endif
#ifndef MCU_CYCLES_PER_LOOP_OVERHEAD
#error "MCU_CYCLES_PER_LOOP_OVERHEAD not defined for this MCU"
#endif
#ifndef MCU_CYCLES_PER_LOOP
#error "MCU_CYCLES_PER_LOOP not defined for this MCU"
#endif
#ifndef MCU_CYCLES_PER_LOOP_OVERHEAD
#error "MCU_CYCLES_PER_LOOP_OVERHEAD not defined for this MCU"
#endif

#define mcu_delay_cycles(X)                                                                                                                     \
	{                                                                                                                                           \
		if (X > (MCU_CYCLES_PER_LOOP + MCU_CYCLES_PER_LOOP_OVERHEAD))                                                                           \
		{                                                                                                                                       \
			mcu_delay_loop((uint16_t)((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP));                                               \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 0)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 1)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 2)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 3)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 4)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 5)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 6)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 7)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 8)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 9)  \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) - (((X - MCU_CYCLES_PER_LOOP_OVERHEAD) / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 10) \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
		}                                                                                                                                       \
		else                                                                                                                                    \
		{                                                                                                                                       \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 0)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 1)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 2)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 3)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 4)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 5)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 6)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 7)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 8)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 9)                                                                    \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
			if ((X - ((X / MCU_CYCLES_PER_LOOP) * MCU_CYCLES_PER_LOOP)) > 10)                                                                   \
			{                                                                                                                                   \
				mcu_nop();                                                                                                                      \
			}                                                                                                                                   \
		}                                                                                                                                       \
	}
#endif

#ifndef mcu_delay_100ns
#define mcu_delay_100ns() mcu_delay_cycles((F_CPU / MCU_CLOCKS_PER_CYCLE / 10000000UL))
#endif

/**
 * provides a delay in us (micro seconds)
 * the maximum allowed delay depends on then MCU
 * */
#ifndef mcu_delay_us
#define mcu_delay_us(X) mcu_delay_cycles(F_CPU / MCU_CLOCKS_PER_CYCLE / 1000000UL * X)
#endif

#ifdef MCU_HAS_ONESHOT_TIMER
	typedef void (*mcu_timeout_delgate)(void);
	extern MCU_CALLBACK mcu_timeout_delgate mcu_timeout_cb;
/**
 * configures a single shot timeout in us
 * */
#ifndef mcu_config_timeout
	void mcu_config_timeout(mcu_timeout_delgate fp, uint32_t timeout);
#endif

/**
 * starts the timeout. Once hit the the respective callback is called
 * */
#ifndef mcu_start_timeout
	void mcu_start_timeout();
#endif
#endif

	/**
	 * runs all internal tasks of the MCU.
	 * for the moment these are:
	 *   - if USB is enabled and MCU uses tinyUSB framework run tinyUSB tud_task
	 *   - if ENABLE_SYNC_RX is enabled check if there are any chars in the rx transmitter (or the tinyUSB buffer) and read them to the mcu_com_rx_cb
	 *   - if ENABLE_SYNC_TX is enabled check if serial_tx_empty is false and run mcu_com_tx_cb
	 * */
	void mcu_dotasks(void);

	// Non volatile memory
	/**
	 * gets a byte at the given EEPROM (or other non volatile memory) address of the MCU.
	 * */
	uint8_t mcu_eeprom_getc(uint16_t address);

	/**
	 * sets a byte at the given EEPROM (or other non volatile memory) address of the MCU.
	 * */
	void mcu_eeprom_putc(uint16_t address, uint8_t value);

	/**
	 * flushes all recorded registers into the eeprom.
	 * */
	void mcu_eeprom_flush(void);

#ifdef MCU_HAS_SPI
#ifndef mcu_spi_xmit
	uint8_t mcu_spi_xmit(uint8_t data);
#endif

#ifndef mcu_spi_config
	void mcu_spi_config(uint8_t mode, uint32_t frequency);
#endif
#endif

#ifdef MCU_HAS_I2C
#ifndef mcu_i2c_write
	uint8_t mcu_i2c_write(uint8_t data, bool send_start, bool send_stop);
#endif

#ifndef mcu_i2c_read
	uint8_t mcu_i2c_read(bool with_ack, bool send_stop);
#endif
#endif
   ```

  Internally the implementation of the MCU must:
    - use a interrupt timer to call mcu_step_cb() and mcu_step_reset_cb() alternately (evenly spaced). Both these ISR run once every step at a maximum rate (set by Grbl's setting `$0`)
    - use a 1ms interrupt timer or RTC to generate the running time and call mcu_rtc_cb(). mcu_dotasks() **MUST NOT BE CALLED HERE**
    - if a hardware USART/UART is used for communications, a RX interrupt that calls mcu_com_rx_cb(unsigned char c) with the received char
    - if a hardware USART/UART and async TX is used, an interrupt on TX empty that calls mcu_com_tx_cb()
    - if interruptible inputs are used they appropriately call mcu_limits_changed_cb(), mcu_controls_changed_cb(), mcu_probe_changed_cb() and mcu_inputs_changed_cb()

   **2. Map all µCNC internal pin names to I/O pins**

   The HAL must know the I/O pin to modify when the core want's to modify STEP0 pin for example. Again...µCNC doesn't care how it's done as long has it does what it is asked...If the switch is flicked on the bulb should turn on... simple.

   **3. Add the new board and mcu libraries to µCNC**

   * The mcu to the `mcus.h` file and give it an ID. Add the needed libraries to load if the MCU is chosen in the `mcudefs.f` file. 
   * Execute the same steps above for files `boards.h` and `boarddefs.h`
   
   **4. Create the project and build**
   From this point on you just need to create a project to run the program. This can be either a `main` file and a `makefile` and build, or using Arduino IDE to compile the project (the appropriate core/board manager must also be installed).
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
	void kinematics_apply_inverse(float *axis, int32_t *steps);

	/*
	Converts from step position to machine absolute coordinates
	This is done after computing position relative to the active coordinate system
	*/
	void kinematics_apply_forward(int32_t *steps, float *axis);

	/*
	Executes the homing motion for the machine
	The homing motion for each axis is defined in the motion control
	In the kinematics home function the axis order of the homing motion and other custom motions can be defined
	*/
	uint8_t kinematics_home(void);

	/*
	Applies a transformation to the position sent to planner.
	This is applied only on normal and jog moves. Homing motions go directly to planner.
	*/
	void kinematics_apply_transform(float *axis);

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
This new HAL config file that wasintroduced in version 1.2.0 is manages the way the generic (and in some particular cases the special pins too) connect to the desired functions or modules.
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