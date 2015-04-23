Using FPGAs comes with a pretty steep learning curve, and it isn't always obvious where to find good information. Rather than duplicate what is already out there, I am going to link to some of the best tutorials and resources I have found.

* [Numato Tutorials](http://numato.com/tutorials) - covers the basics of setting up ISE and getting it working with either the Elbert or Mimas V2 boards. I would definitely starting here.  However, the tutorials currently available don't really go into depth on Verilog or VHDL, or how to use many of the peripherals on their demo boards.

* [Mojo FPGA Tutorials](https://embeddedmicro.com/tutorials/mojo/) - this tutorial comes courtesy of the developer of the Mojo FPGA board, which uses the same Spartan 6 LX9 chip that's on the Numato Mimas V2. This tutorial covers a lot of the basic techniques and concepts that you need to successfully program an FPGA using Verilog.  However, it doesn't go into using many of the specific peripherals.

* [Intro to the Spartan 3E FPGA and VHDL](https://github.com/hamsternz/IntroToSpartanFPGABook/blob/master/IntroToSpartanFPGABook.pdf?raw=true) - this free ebook covers many of the same techniques and concepts as above, but uses VHDL instead of Verilog as its language.  It also has chapters on how to use many of the peripherals. It doesn't give the answers away, but makes you work for them and learn things for yourself. Highly recommended!

* [HamsterWorks Wiki](http://hamsterworks.co.nz/mediawiki/index.php/Main_Page) - by the author of the above tutorial.  Includes many interesting projects for FPGAs and more!

* [Basys 2 Reference Manual](http://digilentinc.com/Data/Products/BASYS2/Basys2_rm.pdf) - the Basys 2 board from Digilent uses the slightly larger version of the Spartan 3 FPGA used on the Elbert and has many of the same peripherals. The manual has an excellent explanation of how the seven segment display and VGA output work, as well as PS/2 keyboards and mice.

* [fpga4fun.com](http://fpga4fun.com/) - this site has a ton of great example projects and source code. The explanations tend to be a little terse, so I would recommend getting familiar with the basics from one of the above tutorials first. The primary language used here is Verilog.

* [OpenCores.org](http://opencores.org/) - a repository of open source IP cores (that is, a block of pre-defined logic that you can incorporate into your designs). This includes CPUs, coprocessors, and controllers for different interfaces such as SD card, VGA, network, serial, spi, and more. A lot of these are pretty complicated for a beginner to use but looking at someone else's source code is a great way to learn.