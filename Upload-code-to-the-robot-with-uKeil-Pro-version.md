# Set up:
1. Look for the information about the DevBoard you'll be using.
    * ARM Proccesor in it
    * Datasheet for the ARM processor (and it's family)

1. Download ST-LINK V# drivers from: [STM32 site](https://www.st.com/en/development-tools/stsw-link009.html). I believe they are only available on Windows.

1. Download the lattest version of MDK-ARM from [here](https://www.keil.com/download/product/). This will also install uKeil IDE. 
    * If you want to be able to _plug and play_ the code, you should first request a temporary uKeil pro version. 

1. Download the necesary drivers from STM32 *Keil Pack Installer* about your chip's family.
    * You can guide yourself by the images:
    * Open Keil IDE
    * Select Family Installer. As shown in the image
    * ![Open family installer](imgEmbSys/cap1.png) 
    * The following window will pop-up 
    * ![Family installer main screen](imgEmbSys/cap2.png) 
    * Look for your device's family on the search bar and download all the packages from "device specific"
    * ![Select packages](imgEmbSys/cap3_LI.jpg) 

1. The following steps vary depending on whether you have the [uKeil Pro version](UploadCode_Pro_uKeil.md) or [not](UpdloadCode_ARMToolChain.md).
***

# Actual steps:
1. Obtain your desired project from Robomaster's or your team's Git. 
1. Open uKeil IDE.
1. On the to left part of the screen:
    * Click project.
    * Open project.
    * Browse your files until you find `something.uvprojx`. It's usually under the MDK-ARM folder (from Robomaster's examples).
    * <img src="imgEmbSys/rm_selectfile.PNG"
     alt="Select file" />
1. Click on the **Magic Wand** from the tools menu.
    * <img src="imgEmbSys/rm_keilMagicWand.PNG"
        alt="Open Magic Wand settings" />
    * The following menu will pop-up:
    * <img src="imgEmbSys/rm_magicWandMenu.PNG"
        alt="Preview Magic Wand menu" />
1. Go to the Debug tab
    * <img src="imgEmbSys/rm_debugconfig.PNG"
        alt="Debug menu" /> 
    * Select ST-Link Debugger
1. Click on the `settings` button next to it
    * If you intalled correctly ST-Link drivers, and the USB stick is connected to the computer, a device will apear.
    *  <img src="imgEmbSys/rm_setup.PNG"
        alt="Select ST-Link in debug tab" /> 
1. Close all menus by saving or clickin ok.
1. Build the project.
    * <img src="imgEmbSys/rm_build.PNG"
        alt="Build project" /> 
1. Upload it `LOAD`.