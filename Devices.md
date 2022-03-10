## Dongle - Silicon Labs Thunderboard

### Storage

The Silcon Labs [EFR32BG22 Thunderboard Kit](https://www.silabs.com/development-tools/thunderboard/thunderboard-bg22-kit) device uses a ARM Cortex-M33 with **512 kB of flash** and **32 kB RAM**. 
In the Pancast dongle application we use flash storage for persisting:
* One Time Passwords
* Device statistics
* Encounter logs  

The current device memory layout in shown in the Simplicity Studio console after a build. The output should look similar to this:
```
section              size        addr
.text_apploader     65472       24576
.text_signature        64       90048
.text              238120       90112
.ARM.exidx              8      328232
.stack               2752   536870912
.data                1432   536873664
.bss                12928   536875096
.heap               15656   536888024
.nvm                24576      328240
.ARM.attributes        54           0
.comment               77           0
.debug_info        466890           0
.debug_abbrev       60723           0
.debug_loc         200633           0
.debug_aranges      10000           0
.debug_ranges       17536           0
.debug_macro       368123           0
.debug_line        453344           0
.debug_str        1853856           0
.debug_frame        33504           0
.stabstr               60           0
Total             3825808
```
Minimum heap and stack size can be modified in [`dongle/config/sl_memory_config.h`](https://github.com/ubc-systopia/pancast-code/blob/main/dongle/config/sl_memory_config.h)