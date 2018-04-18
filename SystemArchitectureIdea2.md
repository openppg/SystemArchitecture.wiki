# Idea2

The goal of this architecture is to minimize the number of PCBs we need to design/make for this project, maximize flight safety and also to minimize the number of wires that need to run from the throttle to the system.  In this architecture there are 3 boards we need to make (colored orange):
* Battery Management System (BMS)
  * based on the TI [bq76940 chipset](http://www.ti.com/lit/ds/symlink/bq76940.pdf)
    * we'll use the [bq7694003](https://www.digikey.ca/product-detail/en/texas-instruments/BQ7694003DBT/296-37789-5-ND/4842191) from Digikey - which has the 3v3 LDO and CRCs
    * can leverage [this github project for the bq76940](https://github.com/nseidle/BMS)
  * XT150 - coming off the battery (from [Hobbyking](https://hobbyking.com/en_us/xt150-connectors-w-6mm-gold-connectors-red-black-5pairs-bag.html) - can use these to series the two 6S packs easily.  Good up to 250A
  * XT90 - also from [Hobbyking](https://hobbyking.com/en_us/nylon-xt90-connectors-female-5pcs-bag.html) - good to 90A
  * JST XH for balancing port - again from digikey [JST XH 7 position](https://www.digikey.ca/product-detail/en/jst-sales-america-inc/B7B-XH-A-LF-SN/455-2252-ND/1651050) - 1 the top and 1 for the bottom 6S packs
* Flight Controller (FC)
  * need to pick the microcontroller.  Probably an arduino so it's easy for everyone.  I'm liking the Teensy 3.5 or 3.6 since they support multiple UARTs, which will be important for ESC RPM feedback.
  * need to control the [Hobbywing XRotor Pro 80A-HV-V3 ESC](http://www.helipal.com/hobbywing-xrotor-pro-80a-hv-v3-esc.html) -- NEED MANUAL
* Throttle Module
  * two main components on the i2c bus
    * [AD5593R](http://www.analog.com/media/en/technical-documentation/data-sheets/AD5593R.pdf) as general purpose I2C ADC/GPIO to drive all I/O and read the [linear potentiometer](http://ecatalog.beisensors.com/viewitems/linear-position-sensors/linear-position-sensor-9600-series-compact-spri)
    * Or use the [Adafruit 3657](https://www.digikey.ca/product-detail/en/adafruit-industries-llc/3657/1528-2441-ND/7902336) [manual](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-seesaw-atsamd09-breakout.pdf)
    * The screen, something like this [OLED module from banggood](https://www.banggood.com/0_96-Inch-4Pin-Blue-Yellow-IIC-I2C-OLED-Display-Module-For-Arduino-p-969144.html?rmmds=search&cur_warehouse=CN)
      * batch 1 and batch 2 are using [this screen](http://amazon.com/Diymall-Serial-128x64-Display-Arduino/dp/B00O2KDQBE)
![](https://github.com/openppg/SystemArchitecture/blob/master/DK_Arch_Idea2.png)

NTS: Could use the [Adafruit 16 channel PWM i2c module](https://www.adafruit.com/product/815)
http://www.analog.com/media/en/technical-documentation/data-sheets/AD5593R.pdf