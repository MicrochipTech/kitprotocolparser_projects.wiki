# Interface Configuration

These instructions are for configuring both the host and client side peripheral interfaces.

## Host-Side Interface Configuration

The host interface, as mentioned previously, can be implemented either with USB or UART. USB is preferred if the target MCU supports it, as this allows for debug logs to be shown through UART, but UART version of KitProtocolParser will also work with CryptoAuthLib.

### USB Peripheral Configuration

The USB peripheral should be configured as follows:
* Should be configured as a USB HID device.
* Vendor ID should be **0x03EB**
* Product ID should be **0x2312**

**Please note that the above VID and PID belong to Microchip Technology, Inc. and cannot be used in a production environment or in any products without express permission from Microchip. These values are provided here to serve development purposes only.**

Many of the configuration parameters can be left to default values, but some things can be device specific, so check if your target MCU has documentation on USB HID configurations. The configuration example for PIC32CX SG41 Curiosity Ultra is shown below.

<center>
<table>
    <tr>
        <td><img src="images/usb_device_layer.jpg" /></td>
        <td><img src="images/hid_function_driver.jpg" /></td>
    </tr>
</table>
</center>

### UART Peripheral Configuration

If UART is desired as the host interface for the kit host, then the UART peripheral corresponding to the pins connected to the Virtual COM device on the development board must be configured as follows:
* Virtual COM UART (for both UART interface and debug logs)
    * 115200 baud
    * 8 data bits
    * No parity
    * 1 stop bit

**This configuration setting is the same for both the UART kit host, as well as for logging output during USB host operation, so this peripheral should always be enabled.** The configuration example for PIC32CX SG41 Curiosity Ultra is shown below.

<center><img src="images/uart_virtualCOM.jpg" /></center>

## Device Side Interface Configuration

The client side peripheral blocks will be configured to be able to communicate with any Crypto Authentication device from Microchip, so that CryptoAuthLib may interact with them through the kit host device.

An outline of how each peripheral should be configured is given below:

* Virtual COM UART (if not already configured, for UART host or logging)
    * 115200 baud
    * 8 data bits
    * No parity
    * 1 stop bit
* SWI UART
    * 115200 baud
    * 7 data bits
    * No parity
    * 1 stop bit
* I2C
    * 100 kHz
    * Default rise and hold times typically OK (50-100ns hold and 100ns rise used for SG41 project)
* SPI
    * 16 MHz
    * SPI Mode 0 or Mode 3
    * 8-bit character size

Be sure to configure the peripherals to use the same pins/pads selected for your board’s MikroBus header as configured in the previous section. Note that the GPIO SWI only requires the pin configuration from the previous section.

The configuration example for PIC32CX SG41 Curiosity Ultra is shown below.

<center> Virtual COM UART (for USB interface logging and UART interface communication) </center>
<center><img src = "images/uart.jpg" /></center><br>

<center> SWI UART </center>
<center><img src = "images/swi_uart.jpg" /></center><br>

<center> I2C Host (Ignore speed warning for now if it appears) </center>
<center><img src = "images/i2c.jpg" /></center><br>

<center> SPI Master (SPI Mode 3) </center>
<center><img src = "images/spi.jpg" /></center><br>

