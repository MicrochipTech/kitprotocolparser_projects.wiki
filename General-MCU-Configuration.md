# General MCU Configuration

To configure the MCU, first determine the interface to the PC (USB/UART). If you are using USB, then the clocking of the device should be from an accurate external oscillator, with the USB peripheral being supplied a 48 MHz clock.

**Note:** For the UART interface, the debug logs will not be available as the COM port will be used for the communication.

## Clock Configuration

An overview of the clock configurations required is as follows:
* Enable the external oscillator.
* Use the external oscillator to generate the PLL input.
* Configure PLL to generate system clock.
* Generate USB clock from the PLL and provide it to the peripheral.

If UART interface is used for the KitProtocolParser, then minimal modifications are required unless MCC gives warnings about clock speeds or baud rates for any of the peripherals.

For the USB interface, modifications are required to provide an accurate 48 MHz clock to the USB
peripheral. The clock generation for each board and device is different, depending on the crystal
on-board and the internal clock generation system of the chip. Some microcontrollers may also support USB SOF based clock generation.

The example below for PIC32CX SG41 Curiosity Ultra should give a good idea of what needs to be done.

To modify the clocks in Harmony, navigate back to the Project Graph and select Clock Configuration from the Plugins drop-down. This will open the Clock configuration window.
* The PIC32CX SG41 Curiosity Ultra has a 12 MHz external crystal oscillator on XOSC 1. So, we will set this value and enable the external oscillator.

<center><img src="images/crystal_osc.jpg"></center><br>

* Configure GCLK Generator 1 to take XOSC1 as the input, with a divider of 12 to generate a 1 MHz clock.

<center><img src="images/gclk_gen1.jpg"></center><br>

* Configure FDPLL 0 to have GCLK 1 as input, and set the multiplier to 119 so that the output is a 120 MHz clock. Now configure FDPLL 1 to also have GCLK 1 as input, with a multiplier of 95 to generate a 96 MHz clock.

<center><img src="images/fdpll0.jpg" width="500" height="145"></center>
<center><img src="images/fdpll1.jpg" width="500" height="145"></center><br>

* Ensure that both FDPLLs are bypassing the DPLL lock by clicking on the gear icon in the box and checking the `Bypass DPLL Lock?` box. This must be done for both instances.

<center><img src="images/dpll_lock.jpg"></center><br>

* Configure GCLK Generator 0 to use FDPLL0 as the input, as to provide the CPU with the 120 MHz clock.

<center><img src="images/gclk_gen0.jpg"></center><br>

* Configure GCLK 2 to use FDPLL1 as the input, with a divider of 2, to generate a 48 MHz clock.

<center><img src="images/gclk_gen2.jpg"></center><br>

* Finally, in the Peripheral Clock Selection box, click on Peripheral Clock Configuration. Scroll down to the USB peripheral and set its source to GCLK 2, providing it with a 48 MHz clock. If any other peripherals gave clock warnings before, they can also be set to use GCLK 2 as their source, or another GCLK can be configured to the desired speed and set here.
* Please note again that each device’s clock configuration options, main clock maximum speed, and
available external clocks will vary, and changes will need to be made to work for your device.
* Ensure you have the correct flash wait states set depending on the CPU clock frequency.

## I/O Configuration

This section will cover setting up the I/O for communication between the Host PC and the secure element. Refer to your device datasheet and board
user guide to determine which peripherals and pins are connected to the MikroBus socket. The required configurations are:
* **USB (if using USB interface)**
    * D-, D+, and USB_VBUS_SENSE
* **UART**
    * TX and RX for the peripheral connected to the COM port
* **I2C**
    * SCL and SDA pins
* **UART SWI**
    * UART TX and RX
* **SPI**
    * SCK, MISO, and MOSI
    * One pin configured as GPIO Digital Output for SPI CS, named `ta100_slave_select` in the HAL. This is the CS/CS0 pin on the MikroBus header.
    * The HAL controls the CS manually, and does not use built-in CS of the SPI peripheral if it has one.
* **GPIO SWI**
    * One pin configured as GPIO Digital Input and Output for GPIO SWI, named `SWI_1WIRE_GPIO`
    in the HAL.
    * This is the PWM pin of the MikroBus header.
* **On-board LED pin, named LED.**

The configuration example for PIC32CX SG41 Curiosity Ultra is shown below.

<center><img src="images/io_config.jpg"></center>