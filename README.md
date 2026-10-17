# FDSKeyTv Known issue list:
##  Version 1.3.5:
1) When number of file is over 256, ROM menu counter is reset to 0 (Rom counter overflow).
    + Rootcause: Number of ROM counter is using just only 1byte at offset 0x1ED6 for number of ROM couter while it is designed to use 2bytes at offset 0x1ED6 as Low byte and offset 0x1ED7 as High byte.
    + Solution: Use 2 bytes at offset 0x1ED6 as Low byte and offset 0x1ED7 as High byte for number of ROM counter.(Detailed in: MagicWildCardRom_Explaination.xlsx)
    + Fix version: 1.3.6
##  Version 1.3.4:
1) Bootloader updating in service menu is not possible due to Im using static RAM for FDS RAW DATA (Not dynamic). This cause the error about resoucre consumption when we select Bootloader update in service menu.
    + Solution: Changed to use dynamic RAM
    + Fix version: 1.3.5
##  Version 1.3.2:
1) When the number of ROM is a multiple of 24 (fills 1 screen page). A screen crash will appear when changing to last page.
    + Solution: Add 1 more  line to inform END OF MENU for next page and no impact when select that line.
    + Fix version: 1.3.4

# FDSKeyTv
* FDSKeyTv's functions just like the original FDSKey.
* One new feature has been added to the settings list, allowing you to choose how to browse games:
  - On TV: The game list will appear on the TV.
  <img width="1044" height="426" alt="image" src="https://github.com/user-attachments/assets/5f57958c-ac6e-4bbc-ae0c-ced38ff20312" />
  <img width="539" height="533" alt="image" src="https://github.com/user-attachments/assets/71ecaed7-5de9-4d8e-a12b-35cf975f30a2" />

  - On OLED: Browse games on the OLED display, just like the original FDSKey.
  <img width="1192" height="495" alt="image" src="https://github.com/user-attachments/assets/065859bd-ec1a-4980-a8ae-57a0496fa157" />
* For details, please see this demonstration: https://www.youtube.com/watch?v=ZjAdUov6Ob8

## Keynotes:
- How to do:
  + Step 1: Download the latest release version.
  + Step 2: Flash the `fdskey_tv_menu.bin` file into address `0x08070000` (currently, this can only be done using an ST-Link or another STM32 debugger).
  + Step 3: Update the firmware by placing `fdskey.bin` onto the SD card and performing the firmware update by holding the 4 buttons..blabla.. (just like the original FDSKey).
  + Step 4: Please place all ROM files in the root directory. Currently, the game list only works from the root folder of the SD card.
  + Step 5: Set the Game List to "On TV" mode in the settings menu.
  + Step 6: Power cycle the device and enjoy.
- After selecting the On TV mode for the GAME LIST option, you need to reboot the device to enter the TV menu mode. Safeguards to prevent potential ROM browsing failures after enabling this mode are currently unavailable.
- In TV mode, the 'L' and 'R' buttons are disabled to preserve the menu function states.
- When the FDSKey is performing read/write operations with the FDS device, all button functions are restricted to prevent known state machine failures.
- To switch back to the original FDSKey features, simply hold the 'L' button during power-up.
- Due to resource limitations of the STM32G0 microcontroller, the rough estimate for the maximum number of ROMs that can be browsed on the TV is currently around 500 files.

# FDSKey
* Goto original repo of ClusterM for detail https://github.com/ClusterM/fdskey

