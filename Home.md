<p><strong>Hardware  Needed:</strong></p>
<ul>
  <li>1x Raspberry Pi</li>
  <li>1x Rocketfish or compatible USB Bluetooth  adapter</li>
  <ul>
    <li>Here is a list of them <a href="http://elinux.org/RPi_USB_Bluetooth_adapters">http://elinux.org/RPi_USB_Bluetooth_adapters</a></li>
  </ul>
  <li>1x Neurosky Mindwave Mobile</li>
  <li>2x Power Adapter/Battery for Raspberry Pi  and servos (1x if you have them combined)</li>
  <ul>
    <li>I used an old spliced cell phone charger  for the servos.</li>
  </ul>
  <li>1x USB Cord for Arduino</li>
  <li>5x Servos</li>
  <li>1x Robotic Hand hooked up to servos.</li>
</ul>
<p> <strong>Software Needed:</strong></p>
<ul>
  <li>Raspbian installed on Raspberry Pi</li>
  <li>Raspberry Pi fully updated – Use this  tutorial <a href="https://www.raspberrypi.org/documentation/raspbian/updating.md">https://www.raspberrypi.org/documentation/raspbian/updating.md</a>  </li>
  <li>Install BlueZ Bluetooth Software – Use  this tutorial <a href="http://www.instructables.com/id/Raspberry-Pi-Bluetooth/">http://www.instructables.com/id/Raspberry-Pi-Bluetooth/</a></li>
  <li>Python 2.7.3 or greater (NOT Python 3.x)  installed</li>
  <li>Install NeuroPy v0.1 library on Raspberry Pi – Use this  tutorial <a href="http://pythonhosted.org/NeuroPy/">http://pythonhosted.org//NeuroPy/</a></li>
  <li>Arduino software (this can be on a  separate computer) to write the Sketch on the Arduino. </li>
  <li>pyserial 2.7 or greater installed – Find it  here <a href="https://pypi.python.org/pypi/pyserial">https://pypi.python.org/pypi/pyserial</a></li>
</ul>
<p><strong>Steps  Taken:</strong></p>
<ul>
  <li>Have  all software installed above.</li>
  <li>Upload  Sketch to Arduino.</li>
  <li>Power  up Raspberry Pi. </li>
  <ul>
    <li>Using  the Raspberry Pi can be done without a screen if you know how to SSH into the  Raspberry Pi.</li>
  </ul>
  <li>Attach  the following to each pin on the Arduino and power 5V and ground to a  breadboard powered separately to an external power supply.</li>
  <ul>
    <li>Thumb  servo to pin 11</li>
    <li>Index  finger servo to pin 10</li>
    <li>Middle  finger servo to pin 9</li>
    <li>Ring  finger servo to pin 6</li>
    <li>Pinkie  finger servo to pin 5.</li>
  </ul>
  <li>Plug  in Arduino into Raspberry Pi via USB cable.</li>
  <li>Get  Neurosky Mindwave Mobile MAC Address. </li>
  <ul>
    <li>This  can be done by putting the Mindwave in pair mode by holding the Pair button for  four seconds after you turn it on. Then you can run from the Raspberry Pi in  Terminal without quotes &ldquo;hcitool scan&rdquo; to give you the MAC Address. </li>
    <li>You  can also do this by pairing it to a smartphone and viewing the MAC Address in  your phone&rsquo;s Bluetooth settings.</li>
  </ul>
  <li>Edit  the Raspberry Pi&rsquo;s RFCOMM.conf file – Use the middle part of this tutorial concerning  RFCOMM <a href="http://blog.dawnrobotics.co.uk/2013/11/talking-to-a-bluetooth-serial-module-with-a-raspberry-pi/">http://blog.dawnrobotics.co.uk/2013/11/talking-to-a-bluetooth-serial-module-with-a-raspberry-pi/</a></li>
  <ul>
    <li>Make  sure you get rid of the # comment symbols for each line under and including  rfcomm0.</li>
  </ul>
  <li>Edit  the python script and put in the Mindwave&rsquo;s MAC Address you got before.</li>
  <li>Then  either run the python script or have it run on the Raspberry Pi on startup.</li>
  <ul>
    <li>Follow  this tutorial to have python scripts run on startup <a href="http://www.raspberrypi-spy.co.uk/2013/07/running-a-python-script-at-boot-using-cron/">http://www.raspberrypi-spy.co.uk/2013/07/running-a-python-script-at-boot-using-cron/</a></li>
  </ul>
</ul>
<p><strong>Visual  Diagram:</strong><br>
  <a href="http://imagizer.imageshack.us/a/img910/2424/gg2C1a.png">http://imagizer.imageshack.us/a/img910/2424/gg2C1a.png</a></p>