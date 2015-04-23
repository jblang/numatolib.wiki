In rare cases, it's possible to brick the Elbert by uploading an invalid bitfile.  Anything that causes the FGPA to output a signal on P129, which is connected to the PIC microcontroller's clock, will potentially disrupt it and prevent reprogramming.  I am not sure exactly what I did wrong, but it involved a few typos in my code as well as incorrectly adding the UCF file to the project. 
 
If this happens to you, there is hope. Connecting the FPGA's PROG_B pin to GND through a resistor will temporarily shut down the FPGA and stop the signal that is interfering with the PIC. As illustrated below, it's possible to plug one leg of the resistor into a the GND on a GPIO connector and wedge the other leg against PROG_B, the bottom pin on the left side of the FPGA:

<img border="0" src="http://2.bp.blogspot.com/-4-9egBH6GW0/VOLeGlGlipI/AAAAAAAABAs/CM2v9s7iZEs/s1600/FullSizeRender.jpg"/>

 
Now plug in the USB cable while the resistor is still pulling PROG_B to ground.  The PIC should initialize normally and the COM port will come back so that you will be able to reprogram the board with the example bin file provided by Numato.  You can prevent the FPGA from outputting anything on the clock pin by adding `CONFIG PROHIBIT = P129;` to your ucf file.  After fixing any remaining problems with your design, reprogram the board and it should work correctly.  