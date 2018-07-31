
# PWM 드라이버에 관한 소개

https://www.youtube.com/watch?v=cTn5aD8ADgA

# I2C사용 준비

https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/configuring-your-pi-for-i2c

smbus를 설치

    sudo apt-get install python-smbus
    sudo apt-get install i2c-tools

    i2c-dev 
    i2c-bcm2708


    sudo i2cdetect -y 0

    sudo i2cdetect -y 1

![0x40](https://cdn-learn.adafruit.com/assets/assets/000/001/700/medium800/raspberry_pi_i2cdetect.png?1396775470)



## PCA9685 16채널 PWM 드라이버 샘플코드

http://abyz.me.uk/rpi/pigpio/examples.html#Python_PCA9685_py

