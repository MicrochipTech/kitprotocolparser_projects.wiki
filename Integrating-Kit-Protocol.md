# Integrating Kit Protocol

These instructions are for adding the Kit Protocol files and the performing the necessary modifications that are required to ensure successful operation.

## Adding Kit Protocol files

* Clone/Copy the **[KitProtocol_Parser](https://github.com/MicrochipTech/KitProtocol_Parser)** folder one step outside of the "firmware" folder of the MCC project.
* Add the following files/folders from the existing KitProtocol_Parser project [(cryptoauth_trust_platform)](https://github.com/MicrochipTech/kitprotocolparser_projects/tree/main/cryptoauth_trust_platform/firmware/src) to the `firmware/src` folder of the MCC project.
    * hal
    * kit_uart
    * usb_hid
    * app.c
    * app.h
    * kitprotocol_parser_config.h

* Once the folders and files are copied over, make sure that all folder source and header files are added to the project in MPLAB X IDE.
* Add the folders to the project include directories.
    * Under `XC32 (Global Options) -> xc32-gcc` select `Preprocessing and messages` from the option drop-down.  Click the `…` for the `Include directories` section. Ensure the relative paths are correct for the project.

<center><img src="images/include_dir.jpg" /></center>

* Add configurations for USB_HID and UART. If only the UART Kit Parser is implemented, only create configuration for UART.
    * Select `Manage Configurations` from project properties and create duplicates of the default configuration.

* Add Preprocessor macros for the configurations.
    * Under `XC32 (Global Options) -> xc32-gcc` select `Preprocessing and messages` from the option drop-down.  Click the `…` for the `Preprocessor macros` section.
    * Add **USB_HID_INTERFACE** for the USB configuration.
    * Add **UART_INTERFACE** for the UART configuration.

* The configurations can be changed easily by using the drop-down in the top toolbar of MPLAB X. Move back to the default configuration before generating any new code in MCC.

<center>
<table>
    <tr>
        <td><img src="images/preprocessor_macros.jpg" /></td>
        <td><img src="images/config_dropdown.jpg" /></td>
    </tr>
</table>
</center>

## Modifying Kit Protocol files

### HAL files modifications

The `hal` folder contains files required for the device side interface, as well as the delay functions. The files that will require modification are the relevant .c files for the device interfaces.

For the I2C, SPI, and SWI UART .c files, change the MCC PLIB function calls to the ones generated for your device.

For example, the  PIC32CX SG41 Curiosity Ultra has SERCOM6 as the I2C peripheral connected to the MikroBus header. So change all the PLIB function calls in `hal_i2c_harmony.c` to SERCOM6.

<center><img src="images/mcc_plib.jpg" /></center>

`hal_swi_gpio_harmony.c` should not require any modification if the SWI pin name was set to “SWI_1WIRE_GPIO” in MCC during pin configuration.

For the delays, set the correct **CONF_CPU_FREQUENCY** for your device in `hal_core_m0plus_base.c`. For example, the  PIC32CX SG41 has 120MHz clock. So, we also modify the delay functions to support this.

<center><img src="images/hal_delays.jpg" height="300" /></center>

### Kit UART file modifications

The `kit_uart` folder contains a .h and .c file that implements the UART interface for the kit host. The .c file here should be modified in the same way as the device interface files in the previous subsection. The PLIB that should be called in these functions is the UART peripheral that connects to the Virtual COM port, so that when configured for UART host interface, the PC can talk to the device.

### App Header and Source Files

The `app.c` and `app.h` files are an important piece of the kit host code. If MCC did not generate these files for you, they may also be copied over from the example [CryptoAuthTrust board project](https://github.com/MicrochipTech/kitprotocolparser_projects/tree/main/cryptoauth_trust_platform/firmware/src). This is where the states of the application are defined, and the USB HID interface is initialized to connect to the host PC.

At this point it is important to note that if you are using implementing the UART host interface and your development board has two separate ports for the Virtual COM and the USB, or you do not have a USB interface at all, you should not allow the USB initialization sequence to run, as it will hang if the USB connection is not detected.  This can be done with compiler directives, which will be shown.

In `app.c` make sure that the includes match those of your own project (in `app.h` as well).  The #ifdef directive at the top of this file will look for the global define made in the two (or one) project configurations.

Scroll down to the `APP_Tasks` function.  If you are creating only the UART interface, or both interfaces, adding an #ifdef around this block of code will help ensure that the UART parser will run if that configuration is selected, and the Target USB is not plugged in. This will bypass the wait for configuration state, which only affects the USB kit parser.

<center><img src="images/app_1.jpg" height="350" /></center>

Scroll down to the case `APP_STATE_MAIN_TASK`. It is also good to move the #if defined at the top to include the check for device configuration, as that is only set true for USB.

<center><img src="images/app_2.jpg" /></center>

At the bottom of the case, add a break statement before the #elif defined statement, and change the else statement checking the UART Read count to an if statement. Change the read count function call in the if statement to the corresponding version generated for your device. The PIC32CX SG41 Curiosity Ultra example is shown below.

<center><img src="images/app_3.jpg" width="500" /></center>

### Main source file

Ensure the `main.c` code is copied over from the CryptoAuthTrust board project. The kit name and application version define statements can be modified as desired.  Always ensure that the function calls for initialization are correct for your project.