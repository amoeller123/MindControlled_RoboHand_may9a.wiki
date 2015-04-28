<p><strong>Hardware  Needed:</strong></p>
<ul>
  <li>1x Raspberry Pi</li>
  <li>1x Rocketfish or compatible USB Bluetooth  adapter</li>
  <li>1x Neurosky Mindwave Mobile</li>
  <li>2x Power Adapter/Battery for Raspberry Pi  and servos (1x if you have them combined)</li>
  <li>1x USB Cord for Arduino</li>
  <li>5x Servos</li>
  <li>1x Robotic Hand hooked up to servos.</li>
</ul>
<p> <strong>Software Needed:</strong></p>
<ul>
  <li>Raspbian installed on Raspberry Pi</li>
  <li>Raspberry Pi fully updated – Use this tutorial <a href="https://www.raspberrypi.org/documentation/raspbian/updating.md">https://www.raspberrypi.org/documentation/raspbian/updating.md</a>  </li>
  <li>Install BlueZ Bluetooth Software – Use this  tutorial <a href="http://www.instructables.com/id/Raspberry-Pi-Bluetooth/">http://www.instructables.com/id/Raspberry-Pi-Bluetooth/</a></li>
  <li>Python 2.7.3 (NOT Python 3.x) installed</li>
  <li>Install NeuroPy v0.1 library on Raspberry Pi – Use this  tutorial <a href="https://pypi.python.org/pypi/NeuroPy/0.1">https://pypi.python.org/pypi/NeuroPy/0.1</a></li>
  <li>Arduino software (this can be on a separate  computer) to program the Sketch. </li>
</ul>
<p><strong>Steps  Taken:</strong></p>
<ul>
  <li>Have  all software installed above.</li>
  <li>Upload  Sketch to Arduino.</li>
  <li>Power  up Raspberry Pi. </li>
  <ul>
    <li>This  can be done without a screen if you know how to SSH into the Raspberry Pi.</li>
  </ul>
  <li>Attach  thumb servo to pin 11, attach index finger servo to pin 10, attach middle finger  servo to pin 9, attach ring finger servo to pin 6, and attach pinkie finger servo  to pin 5.</li>
  <li>Plug  in Arduino into Raspberry Pi.</li>
  <li>Get  Neurosky Mindwave Mobile MAC Address. </li>
  <ul>
    <li>This  can be done by putting the Mindwave in pair mode by holding the Pair button for  four seconds. Then you can run from the Raspberry Pi in Terminal without quotes  &ldquo;hcitool scan&rdquo;. Then it will give you the MAC Address. </li>
    <li>You  can also do this by pairing it to a smartphone and viewing the MAC Address in  your phone&rsquo;s Bluetooth settings.</li>
  </ul>
  <li>Edit  the Raspberry Pi&rsquo;s RFCOMM.conf file – Use the middle part of this tutorial <a href="http://blog.dawnrobotics.co.uk/2013/11/talking-to-a-bluetooth-serial-module-with-a-raspberry-pi/">http://blog.dawnrobotics.co.uk/2013/11/talking-to-a-bluetooth-serial-module-with-a-raspberry-pi/</a></li>
  <ul>
    <li>Make  sure you get rid of the # comment symbols for each line under and including rfcomm0.</li>
  </ul>
  <li>Edit  the python script and put in the Mindwave&rsquo;s MAC Address you got before.</li>
  <li>Then  either run the python script or have it run on Raspberry Pi startup.</li>
  <ul>
    <li>Follow  this tutorial to have python scripts run on startup <a href="http://www.raspberrypi-spy.co.uk/2013/07/running-a-python-script-at-boot-using-cron/">http://www.raspberrypi-spy.co.uk/2013/07/running-a-python-script-at-boot-using-cron/</a></li>
  </ul>
</ul>
<p><strong>Visual  Diagram:</strong><br>
  <a href="http://i136.photobucket.com/albums/q170/amoeller/RoboHand%20Diagram.png~original">http://i136.photobucket.com/albums/q170/amoeller/RoboHand%20Diagram.png~original</a></p>