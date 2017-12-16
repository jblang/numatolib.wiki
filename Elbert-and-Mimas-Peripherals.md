Here are some notes on using the various peripherals provided by Elbert V2 and Mimas V2. The source code for these peripherals is in this repository.<br />
<h2>
Switches, Buttons, and LEDs</h2>
The switches, buttons, and LEDs are fairly self-explanatory. &nbsp;The only tricky part is that the switches and buttons use a pullup resistor so that the signal from them is high when they are off, and low when they are on. &nbsp;The Numato tutorial mentioned above covers wiring up a push button with an LED.<br />
<h2>
Seven-Segment Display</h2>
The next item I tackled was the seven segment display. &nbsp;My goal was to use the dip switches to input a number in binary, then output the number in decimal on the display. &nbsp;This requires three steps:<br />
<br />
<ol>
<li>Convert the binary number to binary-coded-decimal using the&nbsp;<a href="http://en.wikipedia.org/wiki/Double_dabble">double dabble algorithm</a>.</li>
<li>Transform&nbsp;the binary encoding for each digit to a set of signals to light the appropriate segments on the display display.</li>
<li>Multiplex the output across the three digits.</li>
</ol>
<div>
For a more in-depth explanation, check out the Basys 2 Reference manual.</div>
<div>
<h2>
Audio</h2>
To generate a basic tone, you simply need to toggle the pin connected to the speaker at an audible frequency. &nbsp;This can be accomplished by connecting the output to the appropriate bit in a counter. fpga4fun has a&nbsp;<a href="http://www.fpga4fun.com/MusicBox.html">good example</a>&nbsp;on how to do this.<br />
<br />
If you want to get a bit more fancy, you can use a&nbsp;<a href="http://www.fpga4fun.com/PWM_DAC.html">sigma-delta DAC</a>&nbsp;to output more complex sounds using PWM. &nbsp;It's also possible to generate different wave forms and add attack, decay, sustain, and release to create a digital synthesizer. The source code for&nbsp;<a href="https://github.com/rkrajnc/netsid">NetSID</a>&nbsp;is heavily commented with quotes from an interview with Bob Yannes who designed the famous Commodore 64 SID chip. &nbsp;It's a very educational read.</div>
<h2>
VGA</h2>
Generating a VGA signal is a bit more complicated, but still simpler than you might expect. &nbsp;The best explanation I have found is in the Basys 2 Manual.<br />
<br />
The Elbert doesn't have any external memory and only a paltry 6K built-in, which is not enough RAM for a frame buffer. Therefore, it's necessary to calculate the image in real time when programming the Elbert's VGA output. &nbsp;I've managed to display some color bars and munching squares. It should also be possible to do some simple sprites using techniques similar to the Atari 2600, which only had 256&nbsp;<b>bytes&nbsp;</b>of RAM. &nbsp;These techniques are described in depth in the fascinating book&nbsp;<a href="http://www.amazon.com/Racing-Beam-Computer-Platform-Studies/dp/026201257X">Racing the Beam</a>.<br />
<h2>
SD Card</h2>
Using the SD card with the Elbert will be the real challenge. The host interface itself will take a lot of logic, and to use a filesystem would a soft CPU core. &nbsp;For this reason I have decided I will probably skip this on the Elbert and implement it on the Mimas instead.<br />
<h2>
External Peripherals</h2>
I've gotten a serial connection working with Elbert using an external&nbsp;<a href="http://www.amazon.com/PL2303HX-RS232-Cable-Module-Converter/dp/B008AGDTA4/ref=sr_1_1?ie=UTF8&amp;qid=1424138158&amp;sr=8-1&amp;keywords=ttl+usb+cable">USB-to-TTL UART adapter</a>. For this, I used the UART provided with the&nbsp;<a href="http://www.xilinx.com/products/intellectual-property/picoblaze.html">PicoBlaze</a>&nbsp;processor, which is optimized to have a very small footprint on Xilinx FGPAs. &nbsp;Also, be sure to check out fpga4fun's&nbsp;<a href="http://www.fpga4fun.com/SerialInterface.html">explanation</a>&nbsp;of how UARTs work.<br />
<div>
<br /></div>
Though the Numato boards don't have PS/2 ports, you can buy an&nbsp;<a href="http://www.digilentinc.com/Products/Detail.cfm?Prod=PMOD-PS2">adapter</a>&nbsp;from Digilent that will plug into one of the GPIO ports on the Elbert or Mimas. &nbsp;I haven't purchased one of these yet but it's on my to-do list.