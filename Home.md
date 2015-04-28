**Hardware Needed:**
•	1x Raspberry Pi
•	1x Rocketfish or compatible USB Bluetooth adapter
•	1x Neurosky Mindwave Mobile
•	2x Power Adapter/Battery for Raspberry Pi and servos (1x if you have them combined)
•	1x USB Cord for Arduino
•	5x Servos
•	1x Robotic Hand hooked up to servos.

 **Software Needed:**
•	Raspbian installed on Raspberry Pi
•	Raspberry Pi fully updated – Use this tutorial https://www.raspberrypi.org/documentation/raspbian/updating.md  
•	Install BlueZ Bluetooth Software – Use this tutorial http://www.instructables.com/id/Raspberry-Pi-Bluetooth/ 
•	Python 2.7.3 (NOT Python 3.x) installed
•	Install NeuroPy v0.1 library on Raspberry Pi – Use this tutorial https://pypi.python.org/pypi/NeuroPy/0.1 
•	Arduino software (this can be on a separate computer) to program the Sketch. 
**Steps Taken:**
1.	Have all software installed above.
2.	Upload Sketch to Arduino.
3.	Power up Raspberry Pi. 
a.	This can be done without a screen if you know how to SSH into the Raspberry Pi.
4.	Attach thumb servo to pin 11, attach index finger servo to pin 10, attach middle finger servo to pin 9, attach ring finger servo to pin 6, and attach pinkie finger servo to pin 5.
5.	Plug in Arduino into Raspberry Pi.
6.	Get Neurosky Mindwave Mobile MAC Address. 
a.	This can be done by putting the Mindwave in pair mode by holding the Pair button for four seconds. Then you can run from the Raspberry Pi in Terminal without quotes “hcitool scan”. Then it will give you the MAC Address. 
b.	You can also do this by pairing it to a smartphone and viewing the MAC Address in your phone’s Bluetooth settings.
7.	Edit the Raspberry Pi’s RFCOMM.conf file – Use the middle part of this tutorial http://blog.dawnrobotics.co.uk/2013/11/talking-to-a-bluetooth-serial-module-with-a-raspberry-pi/ 
a.	Make sure you get rid of the # symbols for each line under and including rfcomm0.
8.	Edit the python script and put in the Mindwave’s MAC Address you got before.
9.	Then either run the python script or have it run on Raspberry Pi startup.
a.	Follow this tutorial to have python scripts run on startup http://www.raspberrypi-spy.co.uk/2013/07/running-a-python-script-at-boot-using-cron/ 