**Library ที่ใช้ในการควบคุมพอร์ต GPIO**    
* gpiozero  
* RPi  
  
โดยไลบรารี่ **gpiozero** และ **RPi** ติดตั้งมาพร้อมกับ Ubuntu Mate เป็นที่เรียบร้อย  
  
ตัวอย่างการเรียกใช้ไลบรารี่

`from gpiozero import LED`  
  
หรือ  
  
`import RPi.GPIO as GPIO`  
  
**ตัวอย่างการเชื่อมต่อ:**
    
![Wire](https://embeddedcode.files.wordpress.com/2017/01/image2.png)  
ที่มา : https://embeddedcode.wordpress.com/2017/01/18/blinking-an-led-on-the-raspberry-pi/  
  
**ตัวอย่างโปรแกรม:** 

`
import  
gpio  
import  
dd
`
  
**ดาวน์โหลดโปรแกรม:** 
* [pi-LED-01.py](https://github.com/mrolarik/simple-iot/blob/master/raspberry-pi-program/pi-LED-01.py)  
* [pi-LED-02.py](https://github.com/mrolarik/simple-iot/blob/master/raspberry-pi-program/pi-LED-02.py)