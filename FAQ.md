# FAQ and Troubleshooting

_**Jump to section**_
* [FAQ](#faq)
   * [Is µCNC a direct replacement for Grbl?](#is-µcnc-a-direct-replacement-for-grbl)
* [Troubleshooting](#troubleshooting)
   * [µCNC first time install](#µcnc-first-time-install)
   * [µCNC is not communicating](#µcnc-is-not-communicating)
   * [µCNC is communicating but its always in ALARM mode](#µcnc-is-communicating-but-its-always-in-alarm-mode)
   * [µCNC is losing the configuration settings on power up](#µcnc-is-losing-the-configuration-settings-on-power-up)

## FAQ

### Is µCNC a direct replacement for Grbl?
  - Yes.
  - Pinout and settings (mostly).
  - Grbl startup message is also emulate by default. This is required by many Grbl programs. It, s enabled with option EMULATE_GRBL_STARTUP enabled (cnc_config.h).

## Troubleshooting

### µCNC first time install
Please read [this](https://github.com/Paciente8159/uCNC/discussions/830)

### µCNC is not communicating
If you are not getting any communication from µCNC try the following:
  - Try a simple serial terminal like Putty or Termite and send a `?` char to see if the board replies.
  - If you have a pin connected to a led on your board you can configure DOUT31 pin. This pin is usually internally assigned to the activity LED inside the µCNC firmware. If the firmware is running correctly it should at least blink with a 1 second rate. It also blinks faster when communications are being processed.
  - By default µCNC emulates a Grbl welcome message. Some interface software (like Candle, Candle2, and UGS) expect the Grbl startup message and would not recognize µCNC own start up message. This can be modified with option EMULATE_GRBL_STARTUP (cnc_config.h). This option actually also forces some of the messages of µCNC to be more Grbl compliant, like the report status message for configurations with less then 3 axis for example. OpenCNCPilot for example have no problem with this.

### µCNC is communicating but its always in ALARM mode
There are several reasons for this and you need to check them one by one. Again I recommend using a simple serial terminal like Putty or Termite to debug this:
  - Open a terminal and send a `?` char to get the board status. If the status message contains `Pn:` [informations](https://github.com/Paciente8159/uCNC/wiki/Basic-user-guide#real-time-status-reports) you need to check what is being triggered. If you have defined Control Pins (like the emergency stop pin), make sure that they are correctly wired. You can confirm the status of these pins in the status message.
  - Every time you upload µCNC for the first time, or you modify some settings that causes the settings structure to be modified, or the existing settings have some kind of corrupted data, the board will go to ALARM mode automatically, and will only allow unlocking after the user completely resets the board settings with the `$RST=*` command. This is a security measure to prevent you from running the machine with incorrect configurations and accidentally crash it. You can disable this and make it work like normal Grbl by enabling [DISABLE_SAFE_SETTINGS](https://github.com/Paciente8159/uCNC/blob/14b589fd5bfcd9d67cbcbe93d0b4599b72aa8ea2/uCNC/cnc_config.h#L114C14-L114C35) in cnc_config.h file or one of the configuration override files.

One way to confirm this last case is to send a soft reset command `Ctrl+X`. If the settings are corrupt or invalid the controller will include this message on the response:

`[Settings error: $RST=* required]`

### µCNC is losing the configuration settings on power up
This can happen if:
  - Your board does not have some sort of NVM (non-volatile memory like EEPROM or does not support NVM emulation in flash memory)
  - You enabled the [RAM_ONLY_SETTINGS](https://github.com/Paciente8159/uCNC/blob/14b589fd5bfcd9d67cbcbe93d0b4599b72aa8ea2/uCNC/cnc_config.h#L128C7-L128C32) in a configuration file. This setting can be used to prevent NVM wearing and your GUI/sender as an option to upload the settings at startup.
  - You enabled [ENABLE_EXTRA_SETTINGS_CMDS](https://github.com/Paciente8159/uCNC/blob/14b589fd5bfcd9d67cbcbe93d0b4599b72aa8ea2/uCNC/cnc_config.h#L648C13-L648C39) in a configuration file. This option will make settings loading/writing from/to NVM to require a few [extra commands](https://github.com/Paciente8159/uCNC/wiki/Basic-user-guide#additional-settings-commands). Again this allows you to play with the settings before actually recording them to prevent NVM ware.