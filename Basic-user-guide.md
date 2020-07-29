_µCNC basic user guide_

# Using µCNC
Since µCNC was designed over Grbl protocol most of the details regarding interfacing, connecting, commands, jogging and other can be refereed to the [Grbl Wiki page](https://github.com/gnea/grbl/wiki). 
About ~95% of the commands and interfacing is the same except a few minor things that will be covered in this page.

## µCNC commands

For the full list of supported commands by µCNC read [Grbl's configurations wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands). The following commands differ from the existing ones for Grbl.

* ```$I``` - View build info is not implemented on µCNC.
* ```$SLP``` - Sleep command is not implemented on µCNC.

## µCNC configurations

For the full list of settings by µCNC read [Grbl configuration wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration). The following configurations differ from the existing ones for Grbl.

| Settings and sample values | Description |
| --- | --- |
| $0=30000         | Maximum step rate allowed (not used)      |
| $5=0         | [Limit pins invert, mask](#5----limit-pins-invert-mask)       |
| $7=0        | [Control pins invert, mask](#7----control-pins-invert-mask)             |
| $11        | Junction deviation not implemented (this setting exists in the config.h has G64_MAX_ANGLE_FACTOR)       |
| $26        | Home debounce not implemented             |
| $32        | Laser mode not implemented (only on config.h)             |

#### $5 -  Limit pins invert, mask

By default, the limit pins are held normally-high with the MCU's internal pull-up resistor (has configured in the respective boardmap and if supported by the hardware). When a limit pin is high, µCNC interprets this as triggered. This differs from Grbl's default (this way if you forget to plugin the end-stop(NC to ground) for example the limit will be active). For the opposite behavior, just invert the limit pin by masking it with the appropriate int (0-255) value. The following table describes the bit in the value:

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

By default, the control pins are held normally-high with the MCU's internal pull-up resistor (has configured in the respective boardmap and if supported by the hardware). When a control pin is high, µCNC interprets this as triggered. This differs from Grbl's default (this way if you forget to plugin the control button/switch(NC to ground) for example the control will be active). For the opposite behavior, just invert the control pin by masking it with the appropriate int (0-255) value. The following table describes the bit in the value:

| Bit | Limit |
| --- | --- |
| 0         | ESTOP (Emergency stop)      |
| 1         | SAFETY_DOOR (Safety door)      |
| 2         | FHOLD (Feed hold)      |
| 3         | CS_RES (Cycle start/Resume)       |
| 4         | not used       |
| 5         | not used       |
| 6         | not used       |
| 7         | not used       |

_NOTE: For more advanced usage, the internal pull-up resistor on the limit pins may be disabled in boardmap file that matches your board._

## µCNC jogging

To check how jog works on µCNC check the [Grbl jogging wiki page](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging). Jogging behavior should match Grbl.
