Since it is not easy to debug with existence of bootloader, we build and load the main app at 0x8000000 for debug.
In platformio.ini, change the 
```
board_build.ldscript = STM32F103C8Tx_FLASH.ld
``` 
into
```
board_build.ldscript = STM32F103C8Tx_FLASH_debug.ld
```
Note: it will corrupt the bootloader part, to run the normal combination of bootloader + main app, you should reflash the bootloader after debug
