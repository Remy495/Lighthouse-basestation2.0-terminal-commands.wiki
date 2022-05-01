Welcome to the Lighthouse-basestation2.0-terminal-commands wiki!

These commands can be executed to the lighthouse basestation 2.0 through COM.
list of commands from [tab]

# id
View device identification.
Device name and serial number, fw version, and radio/fpga versions.

use:
>id

# reboot
reboots the device

use:
> reboot

# shutdown
shutdown the device

use:
> shutdown

# isp
Invoke bootloader for ISP
Device disconnects and opens a usb drive with firmware file in it. Probably used to flash the new firmware.

use:
> isp

# stats
toggles stats print. Continues to print rotor control values

use:
> stats

# clear
clears stats and the rotor control values gets reset

use:
> clear

# param
????

# genealogy
????

# journal
Access journal information

use:
> journal [list|get [id]|faults|mark]

# perf
Runs simple math benchmark

use:
> perf

# uptime
Prints uptime

use:
> uptime

# dump

# step

# ram

# eeprom

# pwmscan

# pwmcal

# pwmopt

# pwmgain

# crash

# isl58303
Read/write to the isl58303 laser driver register

use:
> isl58303 [reg address] [optional: data to write]

example:
> isl4303 0x00 0xFF

# lis2dh
Read/write to the lis2dh accelerometer registers

use:
> lis2dh [reg address] [optional: data to write]

example:
> lis2dh 0x00 0x11

# auto
Toggle automatic PWM tuning

use:
> auto

# autodebug
Toggle automatic PWM tuning debug (value printout)

use:
> autodebug

# pll
Toggle pll control
??? Have no idea what pll means here.

use:
> pll

# plldebug
Toggle pll value print out
??? still no idea

use:
> plldebug

# freq
Get or set motor frequency

use:
> freq [optional: rotor freqency (Hz)]

example:
> freq       //get rotor speed
> freq 60    //set rotor to 60hz

# factory
Factory test and calibration command.
Tried different values for the param but nothing worked. No idea how it can be used????
Probably used to test HW at the factory

use:
> factory <cmd>

# fpga
Access FPGA registers

use:
> fpga <w/r/o> <addr> [value]

example:
> fpga r 0x12    //reads the register 0x12
> fpga w 0x12 0xff    //write 0xff to the register 0x12

# mode

# motor

# log

# dtm

# dtm_pwr

# serial_dfu

# nonce

# radio

# led_ramp
???