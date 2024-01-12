# Testing the Kit Parser

Testing can be done easily for both the USB and UART versions of the project. This can be done using simple python scripts for both, assuming you have the [CryptoAuthLib Python module](https://github.com/MicrochipTech/cryptoauthlib/tree/main/python) installed on your machine. The TPDS Command Prompt included with your download of TPDS can also be used to run the script. This testing is done with the ATECC608B Trust board connected to the SG41 development board Mikro bus with one ATECC608B TFLXTLS active on the I2C bus, but the configuration chosen for `cfg` can be modified to other devices as well.

### Serial Console Configuration

To view all logging provided by the kit device during use with TPDS, a serial terminal emulator must be used. Tera Term and Putty are two of the most popular software distributions for this.

**Note**: While using a UART host version of the kit protocol, you cannot view logs and must close any serial terminal emulator, or any other software that locks the serial port, as it will interfere with the communication between the PC and the UART host.

The UART log communication should use `8N1 @ 115200 baud`, a very common setting. Below is the serial configuration window that would be used in Tera Term. Be sure to select the correct COM port for your device/PC. Select `Close and New open` once the settings are changed accordingly.

<center><img src="images/teraterm.jpg"></center>

## USB Testing

To test the USB version of the project, ensure the USB configuration is set. Clean and build the project, then Make and Program the device. Then, enter the following in a blank python file.

```python
import cryptoauthlib as cal

cfg = cal.cfg_ateccx08a_kithid_default()
cfg.cfg.atcahid.dev_interface = int(cal.ATCAKitType.ATCA_KIT_I2C_IFACE)
cfg.cfg.atcahid.dev_identity = 0x6C
print(cal.atcab_init(cfg))
```

This script will get the default configuration for the ATECC608B over USB HID interface, set the interface to I2C with address 0x6C, then call `atcab_init` to see if the device is present on the bus. This script should be run in a terminal, so that we can see the printed output.

If the print statement results in 0, then the kit parser is working as expected and can receive and reply to CAL commands from the PC.

## UART Testing

To test the UART version of the project, ensure the UART configuration is set. Clean and build the project, then Make and Program the device. Also, the port number of the Virtual COM port must be known and entered in the following python script for the `port` variable (can be determined using terminal emulator software like Tera Term). Be sure to close the terminal emulator before running the script, as it will hold the port and the script will fail. No log output is available with the UART kit parser.

```python
import cryptoauthlib as cal

cfg = cal.ATCAIfaceCfg()
cfg.iface_type = int(cal.ATCAIfaceType.ATCA_UART_IFACE)
cfg.devtype = int(cal.ATCADeviceType.ATECC608B)
cfg.wake_delay = 1500
cfg.rx_retries = 20
cfg.cfg.atcauart.dev_interface = int(cal.ATCAKitType.ATCA_KIT_I2C_IFACE)
cfg.cfg.atcauart.dev_identity = 0x6C
cfg.cfg.atcauart.port = port
cfg.cfg.atcauart.baud = 115200
cfg.cfg.atcauart.wordsize = 8
cfg.cfg.atcauart.parity = 2
cfg.cfg.atcauart.stopbits = 1
print(cal.atcab_init(cfg))
```

If the print statement results in 0, then the kit parser is working as expected and can receive and reply to CAL commands from the PC.
