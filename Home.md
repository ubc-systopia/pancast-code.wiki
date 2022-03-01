# Pancast Code Wiki




# Logging
Below are steps to record device logs from a PC.

### In all cases:
1. Connect board to the laptop via USB
2. Check the tty device added in your file system. It might be something of the format: \
/dev/tty.usbmodem0006820133211 or /dev/tty.usbserial0006820133211

### Method 1: Using screen on macOS
Install screen (version 4.06 or greater)
https://apple.stackexchange.com/questions/32834/is-there-an-os-x-terminal-program-that-can-access-serial-ports \
To use the screen app:
`$ screen /dev/tty.usbmodem0006820133211 115200` \
To close the screen: ctrl-a-k \
To detach the screen: ctrl-a-d \
To reattach to the screen: `screen -ls; screen -r <pid>` e.g.
```
$ screen -ls 
There is a screen on: 86606.ttys019.mbk-50-92 (Detached)
1 Socket in /var/folders/17/zzq36bt51rs08_rbm2vktz_c0000gn/T/.screen.
$ screen -r 86606
```
To save the logfile: `screen -L -Logfile <filename> /dev/tty.usbmodem0006820133211 115200` (Note: screen version must be >=4.06 to use the -Logfile flag)
### Method 2. Using terminal emulator in SEGGER IDE
3. Install and open SEGGER Embedded Studio. Open Tools > Terminal Emulator > Properties. Set the following values:
Baud Rate: 115200
Data Bits: 8
Port: /dev/tty.usbmodem0006820133211 (same as the tty device above)
4. Then, open Tools > Terminal Emulator > Terminal Emulator (to actually display the prints)
5. Finally, open Tools > Terminal Emulator > Connect /dev/tty.usbmodem0006820133211
6. Observe the logs in the terminal emulator.


### Method 3: Viewing on Eclipse
3. Install and open Eclipse. From toolbar -> Open new Terminal
4. From Launch Terminal Menu popup set:
    Baud Rate: 115200
    Data Bits: 8
    Serial Port: /dev/tty.usbmodem0006820133211 (same as the tty device above)








