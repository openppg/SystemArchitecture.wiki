# Idea2

The goal of this architecture is to minimize the number of PCBs we need to design/make for this project, maximize flight safety and also to minimize the number of wires that need to run from the throttle to the system.  In this architecture there are 3 boards we need to make (colored orange):
* Battery Management System (BMS)
  * based on the TI [bq76940 chipset](http://www.ti.com/lit/ds/symlink/bq76940.pdf)
  * XT150
  * JST XH for balancing port
* Flight Controller (FC)
  * need to pick the microcontroller.  Probably an arduino so it's easy for everyone.  I'm liking the Teensy 3.5 or 3.6 since they support multiple UARTs, which will be important for ESC RPM feedback.
* Throttle Module
  * two main components on the i2c bus
    * [AD5593R](http://www.analog.com/media/en/technical-documentation/data-sheets/AD5593R.pdf) as general purpose I2C ADC/GPIO to drive all I/O and read the potentiometer
    * The screen, something like this [OLED module from banggood](https://www.banggood.com/0_96-Inch-4Pin-Blue-Yellow-IIC-I2C-OLED-Display-Module-For-Arduino-p-969144.html?rmmds=search&cur_warehouse=CN)

![](https://github.com/openppg/SystemArchitecture/blob/master/DK_Arch_Idea2.png)

NTS: Could use the [Adafruit 16 channel PWM i2c module](https://www.adafruit.com/product/815)
http://www.analog.com/media/en/technical-documentation/data-sheets/AD5593R.pdf