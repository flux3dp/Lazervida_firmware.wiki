## Bootloader
The repo of bootloader is a submodule of this repo.

The `Lazervida_Bootloader.bin` is designed to be loaded into address 0x8000000
### build
```
cd bootloader
make clean
make -j8
```

## Main firmware
The `Lazervida.bin` is designed to be loaded into address 0x8009000
### build
```
make clean
make -j8
```

## Others
1. NOTE: There is a magic string between the bootloader and main firmware. Otherwise, it will try to update main app.
2. To create a complete binary, you should use the `create-complete-binary.sh` inside helper_tools
  * It pads the Lazervida_Bootloader.bin and concatenate with magic string and Lazervida.bin into a complete_fw.bin
3. The firmware.bin to be dragged and dropped into the USB storage for the bootloader to update is actually renamed from the built `Lazervida.hex` file instead of the `Lazervida.bin` file
