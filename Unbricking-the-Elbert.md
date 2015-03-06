At one point, by uploading an invalid bitfile, I managed to brick my Elbert. &nbsp;I am not sure exactly what I did wrong, but it involved a few typos in my code as well as an incorrectly adding the UCF file to the project. I've only managed to do this once, so it's not common, but it is possible.<br />
<br />
Whatever I did caused the FPGA to output a signal that interfered with PIC microcontroller's clock. Since the PIC is responsible for reprogramming the FPGA, this prevented me from uploading a new file to fix the problem.<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="http://2.bp.blogspot.com/-4-9egBH6GW0/VOLeGlGlipI/AAAAAAAABAs/CM2v9s7iZEs/s1600/FullSizeRender.jpg" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" src="http://2.bp.blogspot.com/-4-9egBH6GW0/VOLeGlGlipI/AAAAAAAABAs/CM2v9s7iZEs/s1600/FullSizeRender.jpg" height="240" width="320" /></a></div>
<br />
<br />
I managed to recover the board by connecting the FPGA's PROG_B pin to GND through a resistor. It's possible to plug one leg of the resistor into a the GND on a GPIO connector and wedge the other leg against the PROG_B pin, which is the bottom pin on the left side of the FPGA.<br />
<br />
That temporarily shut down the FPGA and stopped the signal that was interfering with the PIC. After that, I unplugged the USB cable and plugged it back in while the resistor was still pulling PROG_B to ground. &nbsp;The PIC initialized normally and the COM port came back on my computer so that I was able to reprogram the board with the example bin file provided by Numato. &nbsp;At that point the board began behaving normally again with the LEDs cycling and the seven segment display counting up from 0 to 9. Afterwards, I was able to reprogram it with my own design after fixing the problems, and it worked correctly.