Welcome to the UCSD-RoboFishy wiki!

In order to use many of the features used in this project, first download and install the WiringPi library from the following link:
http://wiringpi.com/download-and-install/
 

BNO055 IMU Wiring Diagram
------
![BNO055 IMU Wiring Diagram](https://cdn-learn.adafruit.com/assets/assets/000/026/600/medium800/sensors_raspberry_pi_bb.png?1437165275)

For connecting the BNO055 to the RasPi, make sure to follow the steps at:
https://learn.adafruit.com/bno055-absolute-orientation-sensor-with-raspberry-pi-and-beaglebone-black/hardware
for configuring the RasPi. (Note: For Raspi 3, the Adafruit documentation is incorrect, and where you see "ttyAMA0", it should be replaced with "ttyS0".) You may also need to disable bluetooth, which can be done with the following:

Disable bluetooth channel to enable UART connection

sudo nano /boot/config.txt

At the bottom of this file, insert the following lines and comment out dtoverlay=dwc2:

dtoverlay=pi3-disable-bt
enable_uart=1



PCA9685 PWM Driver Board Wiring Diagram
------
![PCA9685 PWM Driver Board Wiring Diagram](https://az835927.vo.msecnd.net/sites/iot/Resources/images/arduino_wiring/dcmotor.png)


DS18B20 Temperature Sensor Wiring Diagram
------
![DS18B20 Temperature Sensor Wiring Diagram](https://pimylifeup.com/wp-content/uploads/2016/03/Raspberry-Pi-Temperature-Sensor-Diagram-v2.png)

BlueRobotics Bar30 Pressure Sensor
------
Green: SCL (3.3V logic)
White: SDA (3.3V logic)
Red: +2.5-5.5V
Black: Ground
