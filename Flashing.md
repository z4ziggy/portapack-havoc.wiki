Note that the HackRF's DFU mode is a hardware feature and will therefore be always available even if updating goes wrong. You can't brick your HackRF with a firmware update.

If something goes wrong, update your HackRF back to a working image like the [original firmware](https://github.com/sharebrained/portapack-hackrf).

# Flashing procedure

Required:
* [CMake 2.8.9 or newer](https://cmake.org/download/)
* [dfu-util 0.7 or 0.8](http://dfu-util.sourceforge.net)

[[Build the binary image|Building from source]] (or use the provided binary [here](https://github.com/z4ziggy/portapack-havoc/blob/master/firmware/portapack-h1-havoc.bin)):

Put your HackRF in DFU mode (keep the DFU button pressed and click on the reset button). Flash the HackRF with the new firmware:

    make program

Alternatively, the HackRF may be flashed by selecting 'HackRF mode' on PortaPack's main menu, and run:

    hackrf_spiflash -w portapack-h1-havoc.bin

This of course only works if the HackRF mode can be accessed. The DFU method should always work no matter what.

# First boot

After updating, the [[play dead mode]] may be enabled; this is indicated by a random firmware error, such as the following:

    Firmware error 0x14008000

To exit this, press: up - down - left - right - center button. You can disable this by editing: settings -> disable login. The setting will be saved for next time.