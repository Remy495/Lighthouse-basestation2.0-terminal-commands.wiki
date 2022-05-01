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
Toggle rotor data dumping.
Toggle rotor data dump. Send command again to toggle it off

Uses:
> dump

# step
Test rotor step response.

Uses:
> step <param>

Have no idea what the params do

# ram
RAM inspect.

Uses:
> ram [start address 0x0 to 0x1fff]

# eeprom
EEPROM inspect and modify. reads and dumps eeprom

Uses:
> eeprom <r|w|e> <addr> <length>   /// eeprom r 0x0 0xff

# pwmscan
Scan coarse PWM speed control. performs rotor pwm scan

Uses:
> pwmscan

# pwmcal
Perform coarse PWM calibration.

Uses:
> pwmcal [stability tolerance] [measurement spins] [stabliizing timeout spins]

# pwmopt
Perform coarse PWM optimization search.

Uses:
> pwmopt

# pwmgain
Perform coarse/fine PWM gain measurement.

Uses:
> pwmgain

# crash
Crash system.

Uses:
> crash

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
Reads the channel number that it is in / sets the channel number

use:
> mode <1~16>

# motor
Manual motor driver control

uses:
motor <?> <?>

<?> unclear what these parameters do yet.

# log
Adjust the log settings

uses:
log

# dtm
Send decimal encoded DTM command params (cmd# <RST, Rx, Tx, End>, ch# <0-39>, pkt len <0-255>, pkt type <PRBS9 0>) to Radio for Testing.

Uses:
> dtm [uart] ...

# dtm_pwr
Adjust DTM power when radio is in idle (reset) mode. Current options are 4, 3, & 0.

Uses:
> 

# serial_dfu
Request Bootloader for Radio and Open UART channel for DFU.

# nonce
Request a new pairing code for the radio.

Uses:
> nonce

# radio
Radio sub-command tree.

Uses:
> radio …

# led_ramp
???