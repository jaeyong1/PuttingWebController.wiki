
# PWM 드라이버에 관한 소개

https://www.youtube.com/watch?v=cTn5aD8ADgA

# 회로 연결

![](https://github.com/jaeyong1/PuttingWebController/blob/master/_github_img/pca9685.jpg)

# I2C사용 준비

https://learn.adafruit.com/adafruit-16-channel-servo-driver-with-raspberry-pi/configuring-your-pi-for-i2c

smbus를 설치

    sudo apt-get install python-smbus
    sudo apt-get install i2c-tools


/etc/modprobe.d/raspi-blacklist.conf  를 nano나 vi로 편집하여 샵# 주석해제

    i2c-dev 
    i2c-bcm2708

2012년 이전 Pi보드면 i2c가 포트0에 물려있음.

    sudo i2cdetect -y 0

옛날 Pi보드면 i2c가 포트1에 물려있음.

    sudo i2cdetect -y 1


이렇게 하면  /dev/i2c-0 또는  /dev/i2c-1 에 있는 모든 주소가 검색되고 표시되는데, 0x40에 PWM드라이버가 뜨면 정상

![0x40](https://cdn-learn.adafruit.com/assets/assets/000/001/700/medium800/raspberry_pi_i2cdetect.png?1396775470)



## PCA9685 16채널 PWM 드라이버 샘플코드

http://abyz.me.uk/rpi/pigpio/examples.html#Python_PCA9685_py

