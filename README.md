W3230 Temperature Controller Plate USER MANUAL<br>
=====================

© 2023 Emile

The W3230 is a cheap Chinese temperature controller with a dual display. The hardware and firmware are re-created and some components are re-used. The firmware used is a clone of the stc-1000 temperature controller, functionality is more or less the same. The new hardware uses the same 7-segment displays, but now has a STM8S105 uC on-board instead of an unknown chinese clone. 

# Changelog

2023-12-10:	First version of W3230 for STM8<br>
2026-12-15:     Update with a ESP8266 Webserver

# Features

* Fahrenheit or Celsius display selectable with **CF** parameter
* PID-controller for heating selectable with adjustable **Kc**, **Ti**, **Td** and **Ts** parameters
* PID-output signal (slow PWM, T=10 sec) present at **SSR output** for connection to a Solid-State Relay (SSR) to control heating
* Up to 6 profiles with up to 10 setpoints and durations
* Each setpoint can be held for 1-999 seconds
* Ramping between setpoint temperatures
* Somewhat intuitive menus for configuring
* Easy displaying of setpoint, thermostat/profile-mode, actual temperature and PID-output (%)
* Two temperature sensors for control of temperature w.r.t. ambient temperature
* Additional FAN control with a one-wire sensor.
* Webserver so that all profiles and temperatures can be set from a web-page

# Using the W3230 firmware

## Navigation and menus

By default the current temperature is displayed in °C or °F on the display, depending on the **CF** parameter. Pressing the 'SET' button enters the menu. Pressing button 'Up' and 'Down' scrolls through the menu items. 
Button 'SET' selects and 'Power' button steps back or cancels current selection.

The menu is divided in two steps. When first pressing 'SET', the following choices are presented:

|Menu item|Description|
|--------|-------|
|Pr0|Set parameters for profile 0 |
|Pr1|Set parameters for profile 1 |
|Pr2|Set parameters for profile 2 |
|Pr3|Set parameters for profile 3 |
|Pr4|Set parameters for profile 4 |
|Pr5|Set parameters for profile 5 |
|Par|Parameter settings menu|
*Table 2: Menu items*

Selecting one of the profiles enters the submenu for that profile.

Pr0-5 submenus have the following items:

|Sub menu item|Description|Values|
|--------|-------|-------|
|SP0|Set setpoint 0|-40 to 300°C or -40 to 600°F|
|dh0|Set duration 0|0 to 999 seconds|
|...|Set setpoint/duration x|...|
|dh8|Set duration 8|0 to 999 seconds|
|SP9|Set setpoint 9|-40 to 300°C or -40 to 600°F|
*Table 3: Profile sub-menu items*

You can change all the setpoints and durations associated with that profile from here. When running the programmed profile, *SP0* will be the initial setpoint, it will be held for *dh0* seconds if *SP1* has the same value as *SP0*. 
If *SP1* has another value than (SP8), the firmware calculates a ramp between these two setpoints. This ramp lasts for *dh0* seconds, until the new setpoint *SP1* is reached. This goes on for every consecutive setpoint and duration.
The profile will stop running when a duration (*dh*) of 0 seconds OR the last step is reached (consider *dh5* implicitly 0). When the profile has ended, the firmware will switch to the setpoint temperature *SP* defined in the settings menu.

The settings menu has the following items:

|Sub menu item|Description|Values|
|---|---|---|
|SP|Set setpoint|-40 to 300°C or -40 to 600°F|
|hy|Hysteresis|-40 to 300°C or -40 to 600°F|
|hy2|Hysteresis 2|-40 to 300°C or -40 to 600°F|
|tc|Set temperature correction|-10 to 10°C or -10.0 to 10.0°F|
|tc2|Set temperature correction 2|-10 to 10°C or -10.0 to 10.0°F|
|sA|Show Alarm|0 = OFF, 1 = ON|
|cd|Cooling Delay|minutes|
|hd|Heating Delay|minutes|
|cF|Celsius or Fahrenheit display|C = Celsius, F = Fahrenheit|
|Hc|Kc parameter for PID-controller in %/°C|0 to 999|
|Ti|Ti parameter for PID-controller in seconds|0 to 999|
|Td|Td parameter for PID-controller in seconds|0 to 999|
|Ts|Ts parameter for PID-controller in seconds|0 to 999|
|Fan|1=Use OW-sensor for FAN control |0 = OFF, 1 = ON|
|Flo|Lower-Limit for FAN control|°C|
|Fhi|Upper-Limit for FAN control|°C|
|Hpl|High Power-limit for PID controller|W|
|Hpt|Total Power at 100% for PID controller|W|
|rn|Run mode: rn=thermostat mode, Pr0..Pr5 selects a profile|rn,Pr0..Pr5|

*Table 4: Settings sub-menu items*

**Setpoint**, well... The desired temperature to keep. The way the firmware works, setpoint is *always* the value the thermostat or the PID-controller strives towards, when not running a profile.

**Temperature correction**, will be added to the K-type thermocouple temperature sensor, this allows the user to calibrate the temperature reading. It is best to calibrate with a another thermocouple connected to a multimeter.

**Celsius or Fahrenheit** can be used to set display mode for temperatures to Celsius or Fahrenheit. Note that the values stored in EEPROM are not directly changed with it, so if you change this, you need to make sure that the stored parameters are updated!

**Hc**, this is the proportional gain for the PID controller.

**Ti**, this is the integral time-constant in seconds for the PID controller. See below for a more detailed explanation.

**Td**, this is the differential time-constant in seconds for the PID controller. See below for a more detailed explanation.

**Ts**, this is the sample-time in seconds for the PID controller. The PID-controller runs every **Ts** seconds. When set to 0, the PID-controller is disabled and only thermostat (on-off) control is enabled. If you set this time too small, the pid-controller becomes too sensitive for changes in temperature. A decent value for temperature control is around 1-5 seconds. See below for a more detailed explanation.

**Run mode**, selecting *Pr0* to *Pr5* will start the corresponding profile running from step 0, duration 0. Selecting *th* will switch to thermostat mode, the last setpoint from the previously running profile will be retained as the current setpoint when switching from a profile to thermostat mode.

## Thermostat control

With thermostat control, the setpoint *SP*, will not change and the controller will aim to keep the temperature to *SP*. The thermostat control runs once every second.

## PID-Control

When the **Ts** parameter is set to a value > 0, the PID-controller is enabled and works in parallel with the thermostat control. The PID-controller uses a sophisticated algorithm (a Takahashi Type C velocity algorithm) where the new output value is based upon the previous output value. The derivation of the algorithm for this controller is given in the .pdf document [PID Controller Calculus](./img/PID_Controller_Calculus.pdf).
The PID-controller is controlled with the *proportional gain*, *integral time-constant*, *differential time-constant* and the *Sample-Time*. They all work closely together. For more information on how to select optimum settings for a PID-controller, please refer to http://www.vandelogt.nl/uk_regelen_pid.php

The pid-output is a percentage between 0 and +100 %. It is in %, so a value of 65 actually means 65 %. This value can be seen by pressing the PWR button once.  

The PID-controlled is set to a **direct-acting** process loop. This means that when the PID-output increases, the temperature (which is the process variable, or PV) also eventually increases. Of course, a true process is usually a complex transfer function that includes time delays. Here, we are only interested in the direction of change of the process variable in response to a PID-output change. Most process loops will be **direct-acting**, such as a temperature loop. An increase in the heat applied increases the temperature. Accordingly, direct-acting loops are sometimes called heating loops.

![Direct-Acting](img/direct_acting.png)<br>
*A Direct-Acting process control loop*

**Source:** the above text and both images are copied from (and slightly adapted) from the DL05 Micro PLC User Manual, which has an excellent chapter (chapter 8) on PID-control.

The pid-output is available as a slow PWM signal (period-time is 10 seconds) on the terminal-bloacks, with the duty-cycle corresponding with the PID-output percentage.
For example: if the pid-output is equal to 20 %, the output is low (0 V) for 8 seconds and high (+5 V) for 2 seconds. This repeats continuously until another pid-output percentage is calculated. 

## Running profiles

By entering the 'rn' submenu under settings and selecting a profile, the initial setpoint for that profile, *SP0*, is used as setpoint. 

From the instant the profile is started a timer will be running, and that timer is incremented every second. If and only if, it has reached the current step duration, *dhx*, current duration will be reset to zero and the current step *St*, will be incremented and the next setpoint in the profile will be used as setpoint.

So, what will happen if the profile data is updated while the profile is running? Well, if that point has not been reached the data will be used. For example profile is running step 3 (with the first step being step 0). Then *SP3* has already been used as setpoint, so changing *SP0* - *SP3* will not have any effect on the current run. However, the duration *dh3* is still being evaluated against the current duration, so changing it will have effect. 

Changing the setpoint, *SP*, when running a profile, will have no effect, since the profile setpoints are being used (as long as the current profile is not finished).

Once the profile reaches the final setpoint, *SP9*, or a duration of zero seconds, it will switch over to thermostat mode and use *SP* as setpoint again.

Finally, to stop a running profile, simply switch to thermostat mode.

## Ramping

The essence of ramping is to interpolate between the setpoints in a profile. This allows temperature changes to occur gradually instead of in steps. Unfortunately, due to hardware limitations, true ramping (or true interpolation), is not feasible. So instead, an approximative approach is used.

Each step is divided into 64 substeps and on each substep, the setpoint is updated by linear interpolation. 

Note, that in order to keep a constant temperature with ramping enabled, an extra setpoint with the same value will be needed (the firmware will attempt to ramp between all setpoints, but if the setpoints are the same, then the setpoint will remain constant during the step). 

## Additional features

By pressing and holding 'up' button when temperature is showing, the current firmware version number will be displayed. 

By pressing and holding 'down' button when temperature is showing, *th* will be displayed if the controller is in thermostat mode. If a profile is running, it will cycle through *Prx* (where *x* is the profile number), current profile step and current profile duration, to indicate which profile is running and the progress made.

By pressing and releasing the 'down' button, the controller cycles through the following temperature sensors:
* Temperature sensor 1 (the main sensor) is displayed in the upper display, the lower display will show the setpoint value. This is the default situation.
* PID-output as a percentage.

# UART / RS232 output

RXD and TXD pins are available for connection to a serial port. Note that all voltages are 5 V level and baudrate is 57600 Baud.
The following commands are available:
* sp: setpoint. type **sp** to show the actual value of the setpoint variable. If you type sp=120, setpoint is set to 12.0 °C.
* pid: pid-output, type **pid** to show the actual pid-output in E-1 %. Type **pid=250** to set pid-output to 25.0 %. Note that this overrules the pid-controller. You can reset this manual mode by typing **pid=-1**.
* rb: type **rb 0123** to read a byte from memory location 0x123.
* rw: type **rw 0123** to read a word from memory location 0x123.
* wb: type **wb 0123 ab** to write byte 0xab into memory location 0x123.
* ww: type **ww 0123 ab23** to write word 0xab23 into memory location 0x123.
* s0: type **s0** to display the W3230 revision number
* s1: type **s1** to display the results of a scan on the I2C-bus. The numbers displayed are the I2C addresses of actual devices found
* s2: type **s2** to display all running tasks with the actual and maximum duration
* s3: type **s3** to display the current value of the one-wire temperature sensor (a DS18B20), e.g. ds18b20_read(): 0, T= 23.5. The first number is the error-code (0 = no error), the second number the actual temperature read from the sensor.

At power-up, the following info is displayed:
* The current revision number

# Development

W3230-STM8 is written in C and compiled using IAR STM8 embedded workbench.

## Useful tips for development

* You will need the STM8S105C6 reference-manual (the datasheet merely lists the hardware related issues).
* The IAR IDE organises the source-files in projects (.ewp) and workspaces (.eww). Use only 1 project per workspace. The default workspace file for W3230-STM8 is w3230_stm8s105.eww.
* A separate scheduler (non pre-emptive) has been added to address all timing issues. See the source files scheduler.c and scheduler.h
* Hardware routines (interrupts, ADC, eeprom) have all been rewritten from scratch, other routines have been copied and adapted from the stc1000p github repository.

# Other resources

Project home at [Github](https://github.com/Emile666/W3230_stm8s105)



