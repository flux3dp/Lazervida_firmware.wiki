## Bootloader
The Lazervida_Bootloader.bin is designed to be loaded into address 0x8000000
### build
```
cd bootloader
make clean
make -j8
```

## Main firmware
The Lazervida.bin is designed to be loaded into address 0x8009000
### build
```
make clean
make -j8
```

## Others
NOTE: There should be a magic string between the bootloader and main firmware

To create a complete binary, you should use the `create-complete-binary.sh` inside helper_tools