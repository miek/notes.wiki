1. Download: https://docs.broadcom.com/docs/9211_4i_Package_P20_IR_IT_FW_BIOS_for_MSDOS_Windows.zip
1. Use unetbootin to flash FreeDOS to a USB stick
1. Copy `sas2flash_dos_rel/sas2flsh.exe`, `Firmware/HBA_9211_4i_IT/2114it.bin`, and `sasbios_rel/mptsas2.rom` from the zip to the FreeDOS stick
1. Unplug any other RAID cards, plug in the LSI and boot the USB stick in the R710
1. Select boot option for FreeDOS only (or something along those lines)
1. Erase: `sas2flsh.exe -o -e 6`
1. Flash: `sas2flsh.exe -o -f 2114IT.BIN -b MPTSAS2.ROM`
1. Check: `sas2flsh.exe -list`

Ref: https://www.broadcom.com/support/knowledgebase/1211161501344/flashing-firmware-and-bios-on-lsi-sas-hbas