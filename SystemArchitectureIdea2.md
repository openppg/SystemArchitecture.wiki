# Idea2

The goal of this architecture is to minimize the number of PCBs we need to design/make for this project, maximize flight safety and also to minimize the number of wires that need to run from the throttle to the system.  In this architecture there are 3 boards we need to make (colored orange):
* Battery Management System (BMS)
  * based on the TI [bq76940 chipset](http://www.ti.com/lit/ds/symlink/bq76940.pdf)
* Flight Controller (FC)
* Throttle Module

![](https://github.com/openppg/SystemArchitecture/blob/master/DK_Arch_Idea2.png)

NTS: Could use the [Adafruit 16 channel PWM i2c module](https://www.adafruit.com/product/815)
http://www.analog.com/media/en/technical-documentation/data-sheets/AD5593R.pdf