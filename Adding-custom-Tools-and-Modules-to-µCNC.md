_**Jump to section**_
* [Adding custom modules to µCNC](#Using-µCNC)
   * [µCNC existing events/delegates](#µCNC-commands)
   * [µCNC configurations](#µCNC-configurations)
   * [µCNC interface](#µCNC-interface)
   * [µCNC jogging](#µCNC-jogging)
   * [µCNC laser mode](#µCNC-laser-mode)

# Adding custom modules to µCNC

µCNC has implemented a module system that allows the user to perform custom actions that get executed in an event/callback fashion style similar to what is done with C#. These modules can be quite useful and perform several things like adding custom custom gcodes to perform actions, or modifying IO states if a given condition is verified.
µCNC already has a few useful modules like PID controller, Encoder module, TMC drivers support and custom G/M code support.

## µCNC existing events/delegates

Without having to modify core code inside µCNC it is possible to hook several already existing events. Here is a list of current events:

| Event | Enable option | Description |
| --- | --- | --- |
| gcode_parse | ENABLE_PARSER_MODULES | Fires when a gcode command was not captured/understood by the core parser is trying to parse the code |
| gcode_exec | ENABLE_PARSER_MODULES | Fires when a gcode command that was not captured/understood by the core parser is going to execute code |
| cnc_reset | ENABLE_MAIN_LOOP_MODULES | Fires when µCNC resets |
| rtc_tick | ENABLE_PARSER_MODULES | Fires every millisecond. This code runs inside the RTC interrupt. Do not run long routines here. |
| cnc_dotasks | ENABLE_PARSER_MODULES | Fires on the main loop running |
| cnc_stop | ENABLE_PARSER_MODULES | Fires when a halt/stop condition is triggered |
| itp_reset_rt_position | ENABLE_MAIN_LOOP_MODULES | Fires when the internal systems reset the machine position |
| settings_change | ENABLE_SETTINGS_MODULES | Fires when a $ setting is changed |
| send_pins_states | ENABLE_PROTOCOL_MODULES | Fires when $P command is printing the pins states |
| input_change | ENABLE_IO_MODULES | Fires when a generic input pin changes state |
| probe_enable | ENABLE_MOTION_MODULES | Fires when the probe is enabled (used by bltouch module) |
| probe_disable | ENABLE_MOTION_MODULES | Fires when the probe is disabled (used by bltouch module) |