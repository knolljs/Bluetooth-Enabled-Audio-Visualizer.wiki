## How to set up the HC-05 Modules
HC-05 Command Mode Wiring Diagram:

![HC-05 Command Mode](https://i.imgur.com/CIiNrCY.png)

To get into AT command mode, wire the HC-05 to the Arduino according to the diagram above. When connecting the VCC pin on the HC-05 to the 5V pin on the Arduino, hold the small button over the pin labeled EN on the HC-05. If the light on the HC-05 is blinking every two seconds, the module is in AT command mode. Disconnect the RX and TX lines from the Arduino and upload an empty sketch(this will need to be done any time you wish to upload a new sketch). Reconnect the RX and TX lines and open the serial monitor. Select "Both NL and CR" and change the baud rate to 38400. Type AT. If the message "OK" prints, then the module is ready for AT commands. If "ERROR:(0)" is received, try typing AT again and you should receive the proper "OK". To check the baud rate type "AT+UART?". To change the baud rate of the HC-05, type "AT+UART=new_baud,0,0" where new_baud is the new baud rate(the slave and master chips should have the same baud rate so be careful). "AT+ROLE?" will return "+ROLE:0" for slave or "+ROLE:1" for master. To change the role of module, type "AT+ROLE=1" to change to master or "AT+ROLE=0" to change to slave. This module should be configured as slave. Type "AT+ADDR?" to retrieve the address. This will return something like "+ADDR:XXXX:XX:XXXXXX" where "XXXX:XX:XXXXXX" is the format of the address. Once the role of the intended slave device has been set to 0 and the address has been retrieved, the slave device should be ready to go. The address will be important later when setting up the Raspberry Pi 3 so be sure to record it.

## Arduino-side Wiring and Setup

![Arduino Circuit](https://i.imgur.com/iZUjB3n.png)

Follow the above circuit diagram to connect the HC-05 to the Arduino and set up the proper wiring for the Neopixel LED strip. Plug the power and ground leads left open near the capacitor into their counterparts on the LED strip. Plug the white lead into the white data pin on the LED strip. Download the arduino code in the code tab and the Arduino should be ready to receive input from the Raspberry Pi.

## Raspberry Pi Setup

Make sure the latest version of Raspbian is downloaded onto the micro SD. Hook up the keyboard, mouse, monitor and power and plug in an ethernet cable. Assuming all the proper files are downloaded, typing `sudo rfcomm connect 0 XX:XX:XX:XX:XX:XX 1` into the terminal should connect the raspberry pi's bluetooth to the HC-05. "XX:XX:XX:XX:XX:XX" is the HC-05's address that was found above but in a slightly different format. Make sure to enter the address in this format. Follow the instructions on the Readme on the CAVA github to properly install CAVA. The instructions should be pretty straightforward, but the config file that you'll need to update may be a little hard to find. It is located in the /home/pi/.config/cava file. If you cannot find it, right click in /home/pi and check that "Show hidden" is on. Look under the "Example_Config" file under the code tab for the settings that were found to work best.

After completing all of the above steps, the system should be ready to go. Look in the "How to Use" page for how to properly run everything. If you run into any issues, the Raspberry Pi forums have are very useful.
