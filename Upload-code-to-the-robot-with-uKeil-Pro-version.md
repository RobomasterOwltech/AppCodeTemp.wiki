# Set up:
1. Look for the information about the DevBoard you'll be using.
    * ARM Processor in it
    * Datasheet for the ARM processor (and it's family)

1. Download ST-LINK V# drivers from: [STM32 site](https://www.st.com/en/development-tools/stsw-link009.html). I believe they are only available on Windows.

1. Download the latest version of MDK-ARM from [here](https://www.keil.com/download/product/). This will also install uKeil IDE. 
    * If you want to be able to _plug and play_ the code, you should first request a temporary uKeil pro version. 

1. Download the necessary drivers from STM32 *Keil Pack Installer* about your chip's family.
    * You can guide yourself by the images:
    * Open Keil IDE
    * Select Family Installer. As shown in the image
    * ![Open family installer](https://github.com/user-attachments/assets/425e2fb9-c914-4afb-ad29-90e0145647b4)

    * The following window will pop-up 
    * ![Family installer main screen](https://github.com/user-attachments/assets/0ac3cf5e-4361-4dae-9ade-7b78cee422e0)

    * Look for your device's family on the search bar and download all the packages from "device specific"
    * ![Select packages](https://github.com/user-attachments/assets/c0868d28-b085-49e8-acf6-6461fd41e9eb)

1. The following steps vary depending on whether you have the [uKeil Pro version](UploadCode_Pro_uKeil.md) or [not](UpdloadCode_ARMToolChain.md).
***

# Actual steps:
1. Obtain your desired project from Robomaster's or your team's Git. 
1. Open uKeil IDE.
1. On the to left part of the screen:
    * Click project.
    * Open project.
    * Browse your files until you find `something.uvprojx`. It's usually under the MDK-ARM folder (from Robomaster's examples).
    * ![rm_selectfile](https://github.com/user-attachments/assets/97d6b85b-75f4-4609-aef9-7c14a612987b)

1. Click on the **Magic Wand** from the tools menu.
    * ![rm_keilMagicWand](https://github.com/user-attachments/assets/44d5d500-7c61-4e97-ab47-7d668b8d0215)
    * The following menu will pop-up:
    * ![rm_magicWandMenu](https://github.com/user-attachments/assets/c3a08ae0-b64d-4805-b518-a713745c09ea)

1. Go to the Debug tab
    * ![rm_debugconfig](https://github.com/user-attachments/assets/a32ccd97-7f6d-40f7-ae71-2f783b27840f)
    * Select ST-Link Debugger
1. Click on the `settings` button next to it
    * If you installed correctly ST-Link drivers, and the USB stick is connected to the computer, a device will appear.
    * 
![rm_setup](https://github.com/user-attachments/assets/5179796c-d1bd-4a80-bc4e-917cacfb4a1b)

1. Close all menus by saving or clicking OK.
1. Build the project.
    * ![rm_build](https://github.com/user-attachments/assets/7790e63d-6b49-492e-b34c-82faa148d2d4)

1. Upload it `LOAD`.