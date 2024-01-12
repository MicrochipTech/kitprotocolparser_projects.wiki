# Introduction

These instructions will outline how to create a KitProtocol_Parser project for any 32-bit MCU from Microchip using MCC Harmony and the existing examples. These instructions will demonstrate using the PIC32CX SG41 on the Curiosity Ultra development board, with an ATECC608B TFLXTLS attached as the secure element for communication testing.

Creating this project requires the user to be able to generate or create peripheral library functions to control the UART, I2C and SPI peripheral functionalities (MCC used to generate these here). The user can also choose to implement the KitParser with a USB interface or UART interface, both of which will be demonstrated here. The end result will be firmware that allows the user to communicate with the board and secure element through the [CryptoAuthLib Python module](https://github.com/MicrochipTech/cryptoauthlib/tree/main/python), with potential for integration with Microchip’s [Trust Platform Design Suite (TPDS)](https://www.microchip.com/en-us/products/security/trust-platform/tpds).

<center><img src="images/block_diagram.jpg" /></center>

## Project Creation

* Start by creating a project for your board in your IDE. For example, open MPLAB X IDE and create a new 32-bit MCC Harmony project. A guide is available in [Microchip Developer Help](https://microchipdeveloper.com/xwiki/bin/view/software-tools/harmony/new-proj-with-mcc/).

* If USB HID functionality is desired (Recommended), select the optional `USB` Harmony Library for download in the MCC Content Manager Wizard.

## Configuration

1. [[General MCU Configuration]]
2. [[Interface Configuration]]

## Integrating Kit Protocol

1. [[Integrating Kit Protocol]]

## Testing

1. [[Testing Kit Parser]]