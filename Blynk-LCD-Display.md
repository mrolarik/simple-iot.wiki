* ในตัวอย่างนี้จะแสดงวิธีการต่อ `Ultrasonic Sensor` เข้ากับ NodeMCU และสั่งการควบคุมผ่าน Blynk หรือ Blynk Server
* การต่อ `Ultrasonic Sensor` สามารถดูได้จากลิงก์ [NodeMCU - Ultrasonic Sensor - Web Server](https://github.com/mrolarik/simple-iot/wiki/NodeMCU---Ultrasonic-Sensor)
![NodeMCU-Ultrasonic](https://hackster.imgix.net/uploads/attachments/289333/mcuhcsr_IdZ5e9SSH4.png?auto=compress%2Cformat&w=900&h=675&fit=min)
ที่มา https://www.hackster.io/mpho_mphego/automated-standup-desk-640adf  
โดย  
```
* VCC --> ไปที่ VU บน NodeMCU
* Trig --> ไปที่ D5 หรือ GPIO 14
* Echo --> ไปที่ D6 หรือ GPIO 12
* GND --> ไปที่ GND/G
```

## ตัวอย่าง Application Blynk
![Blynk-LCD](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-lcd-display-01.jpg)  
* จากตัวอย่างจะมี Widget ชื่อ LCD ปรากฎใน Application Blynk โดยจะมีข้อความแสดงระยะที่วัดได้จาก Ultrasonic Sensor มีค่าเป็นเซ็นติเมตร (cm.)
* วิธีการสร้าง Application Blynk ตั้งแต่เริ่มต้นสามารถอ่านได้จากลิงก์ [Blynk-LED](https://github.com/mrolarik/simple-iot/wiki/Blynk-Application-Control-LED)

## การเพิ่ม Widget LCD
![LCD Display](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-lcd-display-02.jpg)  
* จากตัวอย่างให้เพิ่ม Widget LCD และทำการกำหนดค่า `PIN` ให้เป็นแบบ Virtual และกำหนดให้มีค่าเป็น `V1` ดังนี้  
![LCD Config](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-lcd-display-03.jpg)  

## โปรแกรมที่ใช้ควบคุม

```
```