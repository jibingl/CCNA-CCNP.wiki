# Register Code of Cisco Switches
The register code of a Cisco switch is an 16-bit value used to control the switch behavior during booting process.

### Common Values

Values | Boot From | Boot into | Notes |
-------|-----------|-----------|-------|
0x2102 | Image stored in flash memory | Configuration mode | Default value |
0x2142 | *None* | ROM monitor mode | Bypass startup configuration | 
0x2100 | 1st image found in flash memory | Configuration mode |
0x2101 | 2nd image found in flash memory | Configuration mode |
0x210F | A TFTP server | Configuration mode |
0x2111 | A network boot program (such as BOOTP or DHCP) | Configuration mode |

### How to Config
From congifuration mode:  
```
SW1(config)#config-register 0x2100
SW1(config)#end
SW1#show version
SW1#write memory
```
From ROM monitor mode:  
This is a way to baypass devices authentication. Normally it is for reset the forgotten passwords.
```
rommon1>confreg 0x2142
rommon1>set
rommon1>reset
```



# Error Disabled Ports

### Causes of Errdisable
Possible Reasons | Practical Examples |
-----------------|--------------------|
Duplex mismatch
Port channel misconfiguration
BPDU guard violation | Connect a new switch to a port with `bpdu guard` enabled
UniDirectional Link Detection (UDLD) condition
Late-collision detection
Link-flap detection
Security violation
Port Aggregation Protocol (PAgP) flap
Layer 2 Tunneling Protocol (L2TP) guard
DHCP snooping rate-limit
Incorrect GBIC / Small Form-Factor Pluggable (SFP) module or cable
Address Resolution Protocol (ARP) inspection
Inline power

### Commands for Errdisable
Categories | Usages | Commands Example |
-----------|-------|------------------|
Troubleshoot | Check ports status for errdisable | `show interfaces status` |
Troubleshoot | Check the reason caused the errdiable on a port | `show interfaces g1/0/1 status err-disabled` |
Configure | Display errdisable settings | `show errdisable detect` |
Configure | Disable error-disable detection | `no errdisable detect cause` |





# Reset Configurations
Erase all custom seetings or reset forgotten passwords.

### Factory Configuration Reset
Approach: Delete configuration files and VLAN infomation.
1. Under Global Execution mode, issue `write erase` to delete both start-configuration and running-configuration.
2. Issuing `delete flash:vlan.dat` to delete/reset vlan configuration. 
3. `reload` switches/routers **without save** when prompt for configuration modified.
```
switch#write erase                  //reset configurations (not clear the boot variables, such as config-register and boot system settings)
switch#dir flash:                   //check vlan.dat file before deletation
switch#delete falsh:vlan.dat        //reset vlan configuration
switch#reload                       //reboot devices without save
```

### Password Recovery - Bypass loading *start-config*
#### Approach #1 - Rename *start-config* file
By accessing ROM mode, you may bypass existing start-config file being loaded at the next boot. Then you can get into switch/router without custom configurations and do whatever you need.
1. Connect to console port of the switch/router.
2. Power off the device, then power on and bring it into `switch:` or `rommon>` prompt by breaking normal boot-up process. There are two ways: 
    - Physical buttons: Hold down the _mode_ button located on the front panel, while reconnect the power cable. 
        - Catalyst 3560, 3750: Release the _mode_ button after approximately 15 seconds when the _SYST_ LED turns solid green or off. When release the _mode_ button, the _SYST_ LED blinks green.
        - Catalyst 2900XL, 2500XL: Release the _mode_ button when the LED above _port1x_ goes out. 
        > Notes: The break methods may differ among different cisco models. Always referring to manuals.
    - Software break-key: The devices boot loader detects a _break-key_ input to stop the automatic boot sequence for the password recovery purposes.
        - Hyperterminal: Press _Ctrl_ + _Break_ or send a break signal via menu.
        - Unix terminal: Press _Ctrl_ + _C_ for the break-key.
3. Under recovery mode, find and rename current existing start-config file. Then reboot.
```
switch: flash_init
switch: load_helper
switch: dir flash:
 Directory of flash:/
    5    -rwx    402    <date>    config.text
switch: rename flash:config.text flash:config.old
switch: boot
```
4. After the device boots up, enter galobal configuration mode and name the config file back and load it as running-config.
```
S1(config)# rename flash:config.old flash:config.text
S1(config)# copy flash:config.text system:running-config
```
5. Overwrite the any existing password as you need.

#### Approach #2 - Set Register code 0x2142
```
rommon>confreg 0x2142
rommon>reset
```
> Don't forget to set config-register back `0x2102`, the default value, after erasing configuration.





# Recover IOS Image from ROMMON Mode
The commands available in ROMMON mode are vary in different Cisco devices.  Normally, switches has less than routers.  

### Boot to ROMMON mode
Connect a switch/router at console port through a terminal app, like *Tera Term*.  
For old model switchs:  
- Press and hold the "mode" button while powering on or reloading the switch.
- Keep holding the "mode" button untill seeing `switch:` prompt appeared on your terminal, or the `SYST` light on front panel is stable/off. It is roughly about 10-15 seconds.
For routers:
- Power on or reload the router and keep pressing `break` button of keyboard till `rommon:` prompt appears.

### Uploading File over Console Port via `xmodem/ymodem`
The commands using `xmodem` in a switch is different from router. To use `xmodem`, you need levarage `copy` command in a switch, while a router is able to use `xmodem` as a command directly.  
> Notes: It is not always the case, above experience is based on old Cisco switches and routers manufacturing around 2010s.

Below steps are tested on a switch c2960 series:  

  1️⃣ Initiate/Mount flash drive under ROMMON mode so that you can access it.
  ```
  switch: flash_init
  switch: dir flash:
  ```
  2️⃣ Increase the speed rates of serial connection. It needs to be done on both sides, switch and TeraTerm.
  ```
  switch: set BAUD 115200
  ```
  Edit the searial-rate of the current terminal connection to 115200 as well. Otherwise, you can not type commands on terminal screen properly.  
  3️⃣ Set the switch to be ready to recive the file transsion that costs time as the speed limitation.
  ```
  switch: copy xmodem: flash:c2960-lanbasek9-150-2.ie10.bin
  Begin the Xmodem or Xmodem-1K transfer now...
  CCC
  ```
  4️⃣ From the terminal (TeraTerm) main manu select **File > Transfer > XMODEM > Send**, then chose your .bin file to start transission.

  5️⃣ Check results, reverse the searial-rate and re-boot switch.
  ```
  File "xmodem:" successfully copied to "Flash:c2960-lanbasek9-150-2.ie10.bin"
  switch: dir flash:
  switch: set BAUD 9600
  switch: boot flash:c2960-lanbasek9-150-2.ie10.bin
  Loading "flash:c2960-lanbasek9-150-2.ie10.bin"...@@@@@@@@@@@@@@@@@@@@@@@@@
  ```
  6️⃣ Enter config mode and set the system boot image.
  ```
  switch>enable
  switch#configure terminal
  switch(config)#boot system flash:c2960-lanbasek9-150-2.ie10.bin
  switch(config)#show boot
  ........
  switch(config)#exit
  switch#write
  ........
  switch#reload
  ........
  ```
### Recovering the System Image via `tftpdnld`
This method is only available on routers.  
