**Note:** There is a difference in uploading code and updating firmware for the Dev Board. Firmware is more like a a BIOS, it's a bootloader, the actual robot code is an application.

# Upload code to the board

## Materials:

![materials](https://github.com/user-attachments/assets/6050cf05-070e-403d-a3b3-32f42cb410b4)

* DevBoard
* ST-LINK/J-LINK debugger: 
    * It was recommended to use this one: https://www.amazon.com/-/es/gp/product/B07SFGSSG8/ref=ox_sc_act_title_1?smid=A2K5DI8VX12AN1&psc=1 
    * Or EDU Jtag from [Adafruit](https://www.adafruit.com/product/3571)
* SWD -> 4 pin Dupont cable
* Extention jumpers(Optional)

## Steps 
1. Connect the SWD to the correct pins on your ST-LINK. 
<img width="940" alt="SWD Dev board type C" src="https://github.com/user-attachments/assets/20b681b6-c652-4703-b2b4-3a907e77b48e">
1. Double check your connections
1. Make sure the ST-Link/J-Link firmware is updated (USB stick or box). 
1. Triple check your connections
1. Once you have all of the above, you can follow one of the two versions for uploading code.
> * [Free](../../UpdloadCode_ARMToolChain.md)
> * [uKeil](../../UpdloadCode_ARMToolChain.md)

***
# Upgrading ST-Link/J-Link firmware

**Note:** You'll probably get "DEV_USB_COMM_ERR" when trying to upload if not done.

1. Download and open STM32CubeProgrammer
1. Make sure you have the latest drivers from ST-Link installed
1. Connect the USB stick
1. Select ST-Link on the right panel
1. Click on update firmware
1. Don't worry if at the end, device connection gets lost. It worked just fine to me :D
1. You'll now it's ready once you get the same result from connecting the board with a USB cable or through the debugger
![STM32CubeProgrammer view](https://github.com/user-attachments/assets/c538de9e-3b69-45f5-bff0-25d9b629b390)
    
***
# Update Board Firmware:
1. Download the User guide and read it. It's pretty helpful.
1. Go to RM site
    * Look for your Dev Board's site
    * Click on downloads
    * Download the factory program
1. With the help of a jumper, put the board on DFU mode
    * Check remaining instructions at manual.
    * DFU will allow you to update the board's firmware. However, we didn't.
1. Write the value in memory to write the program. 
<img width="940" alt="Screenshot 2024-08-19 at 12 20 45 p m" src="https://github.com/user-attachments/assets/3870bef1-0ac0-4355-8bfa-5dd9748bff2c">


* Firmware Package: TODO: research