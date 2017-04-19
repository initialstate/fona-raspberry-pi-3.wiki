<img src="https://cloud.githubusercontent.com/assets/10930201/17076267/aa518de4-5063-11e6-9be0-8b37cfddfc35.jpg" width="300" align="left">

The Fona is just a bit tricky to setup with the Pi because it communicates with a serial connection (hence the UART pins, TX, RX). By default any Raspberry Pi uses its hardware serial pins for the kernel serial console, so this needs to be disabled.

[Adafruit's method](https://learn.adafruit.com/fona-tethering-to-raspberry-pi-or-beaglebone-black/setup) didn't work for me on the Pi 3, so I poked around and figured out that it's super easy. All you need to do is edit the /boot/config.txt file (use **sudo** if you receive a permissions error).

`nano /boot/config.txt`

Add `enable_uart=1` to the end of the file. Save the file with Ctrl-X and reboot your Pi to apply the change.

To test the serial connection, we are going to install [PPP](https://ppp.samba.org/) and the serial console "screen" on the Pi. You need an internet connection for this part so make sure you've either got an ethernet connection or setup the Pi's onboard WiFi.

`sudo apt-get update`

`sudo apt-get install ppp screen`

Now we're going to try out our newly installed screen:

`sudo screen /dev/serial0 115200`

Don't freak out - you should see a completely blank window with a cursor at the top. Type in the letters "AT", capitalized and everything, and hit enter. You should see an "OK" appear - that's the Fona talking back to you! You've verified that the serial connection is working and can exit with **Ctrl-A** and typing **:quit**.

If this doesn't work for you, make sure that you rebooted the Pi after changing the /boot/config.txt file and check to see if the red LED on the Fona is blinking rapidly. If the red LED is blinking quickly, there might be a wiring issue, so go back and double check.

[<< Part 2: Wiring](Part-2.-Wiring)- [Part 3: Using the Cellular Connection >>](Part-3.-Using-the-Cellular-Connection)