_**Jump to section**_
* [Using µCNC](#Using-µCNC)
   * [µCNC commands](#µCNC-commands)
   * [µCNC configurations](#µCNC-configurations)
   * [µCNC interface](#µCNC-interface)
   * [µCNC jogging](#µCNC-jogging)
   * [µCNC laser mode](#µCNC-laser-mode)

# Using µCNC
Since µCNC was designed over Grbl protocol most of the details regarding interfacing, connecting, commands, jogging and other can be refereed to the [Grbl Wiki page](https://github.com/gnea/grbl/wiki). 
About ~95% of the commands and interfacing is the same except a few minor things that will be covered in this page.

## µCNC wiring

By default, and as a safety measure, µCNC control pins (Emergency stop, Safety door and feed hold) and all limit switch pins are all set high by internal MCU weak pull up resistors (if the MCU has this feature). This prevents the user from accidentally forgetting to plug/wire an input and run the machine freely, crashing it or causing an accident. That also means that if left unconnected, Emergency stop will always be active upon plugin µCNC, and prevent any kind of motion or command appearing to be locked. There are 3 ways of overcoming this.

1. **This only works up to version 1.4.0-rc.** Short the ESTOP pin to ground. After this µCNC should reset and emergency alarm should be normalize. You can mask/invert command pins via setting [$7](https://github.com/Paciente8159/uCNC/wiki/Basic-user-guide#7----control-pins-invert-mask). After masking/inverting control pins Emergency stop will be active again. At this point remove the short to ground to unlock/reset µCNC.

1. **This only works from version 1.4.0 and future versions.** Go to cnc_config.h file and uncomment the INVERT_EMERGENCY_STOP option to invert the Emergency stop input logic. Recompile and upload the firmware. 

1. You can disable all control pins by setting option `DISABLE_ALL_CONTROLS` in the cnc_config.h file. By doing this also all control pins will be undefined in the HAL.

1. It's also possible to disable the weak pull up resistor for your specific board. This will leave the board more susceptible to EMI noise and false triggers. To disable weak pull up resistor read the info about [board/pinout customization](https://github.com/Paciente8159/uCNC/wiki/ALL-MCU:-Customizing#input-pin-options) in the wiki.

## µCNC commands

For the full list of supported commands by µCNC read [Grbl's configurations wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands). The following commands don't match the existing ones in Grbl.

### µCNC system commands

* ```$I``` - View build info is implemented on µCNC but has to be enabled via `ENABLE_SYSTEM_INFO` option in the in cnc_config.h.

This will print out 2 messages similar to Grbl's $I command.
The first will print the version µCNC version and board name. Here is an example:

```[VER:uCNC v1.4.0 - Arduino UNO]```

After that it will print a message with some info on enabled options. The format will be:

```[OPT:<Option codes separated by comma>,<planner buffer size>, <interface letter><rx buffer size>]```

* The interface letter will be blank if the hardware serial is used or U if USB is used. Future letters might be added.

Possible option codes are:

| Option code | Description |
| --- | --- |
| Cn         | Cartesian kinematic followed by the number of axis      |
| XYn         | CoreXY kinematic followed by the number of axis      |
| Dn         | Linear delta kinematic followed by the number of axis      |
| Tn         | n being the number of tools      |
| N         | Enabled N word parsing (line numbers)      |
| 16B         | 16-Bit bresenham enabled      |
| S         | S-curve acceleration enabled      |
| NI         | Alternative interpolator step generator      |
| IE         | Emergency stop inverted      |
| DC         | Disabled all control input pins      |
| DL         | Disabled all limit switch input pins      |
| DP        | Disabled probe input pin      |
| XC        | Enabled extra system commands      |
| F        | Enabled fast math      |
| LP        | Enabled linear actuator planner      |
| SK        | Enabled axis skew correction      |
| SKXY        | Enabled axis skew correction only for xy plane      |
| DSSn_nnn        | Dynamic step spread followed by the maximum level and cutoff frequency      |

* ```$SLP``` - Sleep command is not implemented on µCNC.
* ```$SS $SL and $SR``` - Check [µCNC configurations](#µCNC-configurations) for more informations. These commands can be enabled via `ENABLE_SETTING_EXTRA_CMDS` in cnc_config.h.
* ```$P``` - View the configured pins states. This prints a formatted message ```[<pin type>:<internal pin number>:<pin value>]```with each pin state/vale. This command can be enabled via `ENABLE_SETTING_EXTRA_CMDS` in cnc_config.h.

| Pin type | Description |
| --- | --- |
| SO         | Special Output Pin (Step, Dir and Step Enable pins)      |
| P         | PWM Output Pin (PWM pins)      |
| O         | Generic Output Pin (DOUT output pins)      |
| SV         | Servo Pin (SERVO output pins)      |
| SI         | Special Input Pin (Limit, Control, and Probe pins)      |
| A         | Analog Input Pin (Analog input pins)      |
| I         | Generic Input Pin (DIN input pins)      |
| STEPS        | Each motor position in steps (separated by commas)      |

This command can be disabled via `ENABLE_SETTING_EXTRA_CMDS` in cnc_config.h.

### µCNC gcode commands

* ```G10 L20 Pn``` - Is not supported by µCNC. Grbl states that ```G10 L20 Pn``` is part of the NIST RS274NGC standard. But reading the document I didn't find this definition, so L20 is not accepted as part of G10 syntax. Only ```G10 L2 Pn``` commands are accepted. Also to store homing coordinates in EEPROM ```G10 L2 P28``` and ```EEPROM G10 L2 P30``` are supported. This is more inline with the NIST RS274NGC standard.
* ```G28.1``` - Is not supported by µCNC. The same effect is achieved by doing a ```G10 L2 P28``` command as stated above. To match Grbl's interface this may be added later on.
* ```G30.1``` - Is not supported by µCNC. The same effect is achieved by doing a ```G10 L2 P30``` command as stated above. To match Grbl's interface this may be added later on.
* ```G91.1 (relative IJK in arc commands)``` - Is not supported by µCNC. This is not part of the NIST RS274NGC standard. 
* ```G92.1``` - Is supported by µCNC. This cancels offset coordinate systems and resets the offset parameters as defined by RS274.
* ```G92.2``` - Is supported by µCNC. This cancels offset coordinate systems but do not reset parameters as defined by RS274. 
* ```G92.3``` - Is supported by µCNC. This apply previously defined parameters to offset coordinate systems as defined by RS274.
* ```G93.4``` - Is supported by µCNC. This apply previously defined parameters to offset coordinate systems as defined by RS274.
* ```M6``` - Is supported by µCNC. This allows to make a tool change as defined by RS274.
* ```M10``` - Is supported by µCNC. This command is available if SERVO type pins are configure. Controls the servo sinal control type pins. Is not defined by RS274.
Usage: M10 P[x] S[yyy] where x is the servo number and yyy pwm vale from 0 to 255.
* ```M42``` - Is supported by µCNC. This command can change the state of any generic output, pwm or servo Pin. It's not defined by RS274.
Usage: M42 P[xxx] S[yyy] where x is the pin internal µCNC number and yyy pwm vale from 0 to 255.

_**Note:** G92.x offsets are stored in non volatile memory in µCNC version 1.0.x. From version 1.1.x forward this will only be kept in RAM. Values will be mantained during a soft reset, but a hard reset will delete previous values._

## µCNC configurations

For the full list of settings by µCNC read [Grbl configuration wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration). The following configurations don't match the existing ones in Grbl.

| Settings and sample values | Description |
| --- | --- |
| $5=0         | [Limit pins invert, mask](#5----limit-pins-invert-mask)       |
| $7=0        | [Control pins invert, mask](#7----control-pins-invert-mask)             |
| $11        | Different implementation from junction deviation. Instead this value stands for junction cosine factor (value must be set between -1.0 and 1.0 If set to 0.0 is the same as exact path mode (G61) and -1.0 is the same as exact stop mode (G61.1))       |
| $37 to $39         | [Axis skew compensation](#37-to-39----axis-skew-compensation)       |
| $40 to $70         | [PID controllers parameters](#40-to-70----pid-controllers-parameters)       |
| $80=1         | [Default tool at startup](#80-to-96----tool-settings)       |
| $81 to $96         | [Tool length offset](#80-to-96----tool-settings)       |
| $106        | [Delta kinematic arm length](#106----delta-kinematic-arm-length)             |
| $107        | [Delta kinematic radial difference between the arm's tower joints and the effector joints](#107----delta-kinematic-radial-difference-between-the-arms-tower-joints-and-the-effector-joints)             |
| $140 to $147        | [Backlash compensation of stepper motor 0 (in steps)](#140-to-147----backlash-compensation)             |

#### $5 -  Limit pins invert, mask

By default, the limit pins are held normally-high with the MCU's internal pull-up resistor (has configured in the respective boardmap and if supported by the hardware). When a limit pin is high, µCNC interprets this as triggered. This differs from Grbl's default (this way if you forget to plugin the end-stop(NC to ground) for example the limit will be active). For the opposite behavior, just invert the limit pin by masking it with the appropriate integer (0-255) value. The following table describes the bit in the value:

| Bit | Limit |
| --- | --- |
| 0         | LIMIT_X       |
| 1         | LIMIT_Y       |
| 2         | LIMIT_Z       |
| 3         | LIMIT_A       |
| 4         | LIMIT_B       |
| 5         | LIMIT_C       |
| 6         | should always be 0       |
| 7         | LIMIT_X2 or LIMIT_Y2 or LIMIT_Z2       |

_NOTE: For more advanced usage, the internal pull-up resistor on the limit pins may be disabled in boardmap file that matches your board._

#### $7 -  Control pins invert, mask

By default, the control pins are held normally-high with the MCU's internal pull-up (has configured in the respective boardmap and if supported by the hardware). When a control pin is high, µCNC interprets this as triggered. This differs from Grbl's default (this way if you forget to plugin the control button/switch(NC to ground) for example the control will be active). For the opposite behavior, just invert the control pin by masking it with the appropriate integer (0-255) value. The following table describes the bit in the value:

| Bit | Limit |
| --- | --- |
| 0         | ESTOP (Emergency stop)*      |
| 1         | SAFETY_DOOR (Safety door)      |
| 2         | FHOLD (Feed hold)      |
| 3         | CS_RES (Cycle start/Resume)       |
| 4         | not used       |
| 5         | not used       |
| 6         | not used       |
| 7         | not used       |

_NOTE: For more advanced usage, the internal pull-up resistor on the limit pins may be disabled in boardmap file that matches your board.
ESTOP bit will only work up to version 1.4.0-rc. After that this setting is modified via option INVERT_EMERGENCY_STOP in the cnc_config.h file_

#### $37 to $39 -  Axis skew compensation

When axis skew compensation is enabled these value allow to compensate skew deformations for XY, XZ and YZ planes on cartesian machines

The factors are calculated like in Marlin
```
/**
 * Bed Skew Compensation
 *
 * This feature corrects for misalignment in the XYZ axes.
 *
 * Take the following steps to get the bed skew in the XY plane:
 *  1. Print or draw a test square (e.g., https://www.thingiverse.com/thing:2563185)
 *  2. For XY_DIAG_AC measure the diagonal A to C
 *  3. For XY_DIAG_BD measure the diagonal B to D
 *  4. For XY_SIDE_AD measure the edge A to D
 *
 * Skew factors need to be computed and set manually:
 *
 *  - Compute AB     : SQRT(2*AC*AC+2*BD*BD-4*AD*AD)/2
 *  - XY_SKEW_FACTOR : TAN(PI/2-ACOS((AC*AC-AB*AB-AD*AD)/(2*AB*AD)))
 *
 * If desired, follow the same procedure for XZ and YZ.
 * Use these diagrams for reference:
 *
 *    Y                     Z                     Z
 *    ^     B-------C       ^     B-------C       ^     B-------C
 *    |    /       /        |    /       /        |    /       /
 *    |   /       /         |   /       /         |   /       /
 *    |  A-------D          |  A-------D          |  A-------D
 *    +-------------->X     +-------------->X     +-------------->Y
 *     XY_SKEW_FACTOR        XZ_SKEW_FACTOR        YZ_SKEW_FACTOR
 */
```

#### $40 to $70 -  PID controllers parameters

These parameter set the PID Kp, Ki and Kd values for each defined PID controller module. The settings index-4 aligned for each PID parameter group.

```
PID0 Kp, Ki and Kd are stored in settings $40, $41 and $42 respectively.
PID1 Kp, Ki and Kd are stored in settings $44, $45 and $46 respectively.
PID2 Kp, Ki and Kd are stored in settings $48, $49 and $50 respectively.
...
PID7 Kp, Ki and Kd are stored in settings $68, $69 and $70 respectively.
```

#### $80 to $96 -  Tool settings

$80 sets the default tool loaded at startup.
Parameters $81 to $96 set the length offset to each of the 16 possible tools that can be configured in µCNC. These values can be loaded via `G43 Hn` with n being the tool index.

#### $106 -  Delta kinematic arm length

**experimental feature**
When using the kinematics for linear Delta machines this value should be set to the length of the delta arms (in mm) (assuming all arms have the same length)

#### $107 -  Delta kinematic radial difference between the arm's tower joints and the effector joints

**experimental feature**
When using the kinematics for linear Delta machines this value should be set to the radial difference between the arm's tower joints and the effector joints (in mm).

This is equivalent to measure the distance of the projected horizontal points of the joints of one when all towers are at the same height.

```
o <--tower joint
|\
| \
|  \
|   \
|    \   <--arm
|     \
|      \
|       \
|________\o <---effector joint

|---------|
   $107
```

#### $140 to $147 -  Backlash compensation

Each parameter $140 to $147 can set the number of steps to compensate for backlash on the system. This is enabled via config file. $140 sets the backlash compensation value for STEPPER0, $141 sets the backlash compensation value for STEPPER1, etc.

### Additional settings commands

A new set of commands allow a more granular control over the settings stored in EEPROM/Flash to prevent wearing (optional build config `ENABLE_SETTING_EXTRA_CMDS` in cnc_config.h).
When enabled all Grbl [`$x=val`](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#and-xval---view-and-write-grbl-settings) are only changed in SRAM.
3 additional commands are added:

#### $SS - Settings save. This stores all values to EEPROM/Flash.
#### $SL - Settings load. This loads all values from EEPROM/Flash.
#### $SR - Settings reset. This loads all default values from ROM.

## µCNC interface

µCNC's interface is very similar to Grbl but some features are not yet implemented or have extra codes. The full list of interface messages can be check at [Grbl interface wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Interface). The following messages, errors and reports don't match Grbl.

### Streaming a G-Code Program to µCNC

µCNC only implements the recommended streaming protocol which is simple Send-Response. Since most applications that work with Grbl also use this protocol there was no point in implementing other less reliable protocols.

### µCNC Response Messages

Besides the existing error and alarm codes used in Grbl the following codes are added to µCNC.

#### Errors
| ID | Error Code Description |
|:-------------:|----|
| **`39`** | A comment is in an invalid format. |
| **`40`** | An invalid tool number was chosen. |
| **`41`** | Issued motion command (except G0) without setting the feed rate. |
| **`42`** | Failed to write settings to non volatile memory (programming error). |
| **`43`** | Failed to write settings to non volatile memory (write protected). |
| **`44`** | Program has ended (after an M2 or M30 command). A soft reset is needed before accepting new Gcode. |
| **`45`** | Probing was successful. |
| **`46`** | Canned cycle command is missing word P. |
| **`47`** | Canned cycle command is missing word Q. |
| **`48`** | Canned cycle command issued with active inverse feed rate mode. |
| **`49`** | Canned cycle command issued with active radius compensation mode. |
| **`50`** | Canned cycle command requires spindle to be turning clockwise. |
| **`255`** | A critical failure of some sort has happen. This can be any failure of a safety mechanism in the interlocking loop check. |

#### Alarms
| ID | Alarm Code Description |
|:-------------:|----|
| **`10`** | Homing position with dual drive axis (auto square) was not achieved. |
| **`11`** | Homing can not start due to a prior active limit alarm. |

### µCNC Push Messages
#### Feedback Messages
µCNC supports feedback messages inserted in comments like defined in the NIST RS274NGC.
If this option is enabled, when presented with a comment µCNC will output the comment in a Non-Queried Feedback Message ```[MSG: ]``` 
```[OPT:]``` Queried Feedback Messages are not implemented on µCNC.

#### Real-time Status Reports
- **Input Pin State:**

   - ```Pn:XYZABCPDHR``` indicates which input pins µCNC has detected as 'triggered'.

   - Each letter of `XYZABCPDHR` denotes a particular 'triggered' input pin.

   - `X Y Z A B C` XYZABC limit pins, respectively
   - `P` the probe pin.
   - `D H R` the door, hold, emergency-stop, respectively.

   _Note: Start-Resume pin does not have a status flag as in Grbl._  
   _Note2: Grbl reset pin in µCNC is replaced by Emergency stop._ 

## µCNC jogging

To check how jog works on µCNC check the [Grbl jogging wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging). Jogging behavior should match Grbl.

## µCNC laser mode

Since µCNC v1.2.0 this is now fully capable of driving a laser engraver/cutter. For more info check the [Grbl laser mode wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Laser-Mode). It's possible to completely disable this feature in the cnc_config.h file
