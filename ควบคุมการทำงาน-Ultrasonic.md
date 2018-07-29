## ตัวอย่างการเชื่อมต่อ 
![RPi-ultrasonic](https://cdn-images-1.medium.com/max/1200/1*bC4J9d2KhvPSHjEKUz4-1g.png)
ที่มา - https://hackernoon.com/android-things-basics-measure-distance-with-ultrasonic-sensor-3196fe5d7d7c

Ultrasonic sensor  
![ultrasonic](https://cdn-images-1.medium.com/max/800/1*ODZShyJXz7Hi_J9VEbGa-Q.jpeg)

## Connect ultrasonic pin to RPi 
เชื่อมต่อสายระหว่าง ultrasonic sensor ไปยัง RPi 
* VCC --> 5V (Pin 2)
* Trig --> GPIO 21 (Pin 40)
* Echo --> GPIO 20 (Pin 38)
* GND --> GND (Pin 34)

![RPi-GPIO](https://cdn-images-1.medium.com/max/800/1*bC4J9d2KhvPSHjEKUz4-1g.png)  

## ตัวอย่างโปรแกรม
ตัวอย่างโปรแกรมได้ดัดแปลงมาจากบทความในเว็บไซต์ [ModMyPi](https://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi) โดยได้ดัดแปลงการเชื่อมต่อสายจากบทความในเว็บไซต์ [Hackernoon](https://hackernoon.com/android-things-basics-measure-distance-with-ultrasonic-sensor-3196fe5d7d7c)