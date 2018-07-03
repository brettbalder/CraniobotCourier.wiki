You can't use the Arduino IDE to upload g2core like you can with most programs. I did all of my work on a Mac, so Windows users will have to find out another way, but googling should yield results if you are persistent. Again, start with this [wiki](https://github.com/synthetos/g2/wiki/Flashing-g2core-with-Windows) for help.

Here is the process for MacOS

1) You will need to download something called "bossac" found [here](https://github.com/arduino/arduino-flash-tools). It is a tool for uploading binary files to Atmel SAM ARM CPUs, such as the one found on the Arduino Due

2) Find the location on your computer where this file is stored and write it down. On my computer it was ``/Users/brettbalder/GitHub/arduino-flash-tools/tools_darwin/bossac/bin``

3) Next, find the location of your built g2core binary file that you wish to upload to the Arduino. For me it was ``/Users/brettbalder/GitHub/g2/g2core/bin/Craniobot-CranioShield/g2core.bin``

4) Connect the Due to your computer with a USB cable. The Due has two USB ports; if you look on the bottom of the Due, one says "Programming" (it is located closer to the barrel jack). Use this port for programming the Arduino. The other is used for sending and receiving Gcode to the machine once it g2core has been flashed to it.

5) The Arduino has to be erased before you flash it. To do so, power up the Arduino and then press and hold the "erase" button (tiny button near the middle of the board) for a few seconds. If the LED stops blinking, it has been erased. If you don't do this, the bossac application will throw an error about not finding the right port.

6) Open up terminal

7) In the terminal window, move to the directory you found in step 2 using:
 ``cd /Users/brettbalder/GitHub/arduino-flash-tools/tools_darwin/bossac/bin``

7) Use the bossac application to flash g2core to the Arduino using:

  ``./bossac -e -w -v -b /Users/brettbalder/GitHub/g2/g2core/bin/Craniobot-CranioShield/g2core.bin``

  If all goes well you should see something like:

  ``Device found on cu.usbmodem1411.
  Erase flash.
  Write 166320 bytes to flash
  [==============================] 100% (650/650 pages).
  Verify 166320 bytes of flash
  [==============================] 100% (650/650 pages).
  Verify successful.
  Set boot flash true.``

