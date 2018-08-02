* เริ่มต้นด้วยการติดตั้ง Blynk Server เพื่อใช้งานส่วนตัว การติดตั้งสามารถอ่านเพิ่มเติมได้จากลิงก์ [https://github.com/mrolarik/simple-iot/wiki/Blynk-Server]
* จากนั้นติดตั้ง Application Blynk ลงบนโทรศัพท์มือถือ ซึ่งสามารถใช้งานได้ทั้งระบบ Android และ ios
* เมื่อติดตั้ง Application Blynk เสร็จเรียบร้อยให้ทำการต่อหลอด LED เข้ากับ NodeMCU ดังรูป  
โดย 
```
* LED หลอดแรกต่อเข้ากับ GPIO 16 หรือ D0
* LED หลอดที่สองต่อกับ GPIO 05 หรือ D1
* LED (ขาสั้น) ต่อกับ Ground (GND) 
```
![NodeMCU1](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-nodemcu-01.jpg)
![NodeMCU2](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-nodemcu-02.jpg)

* ขั้นตอนต่อมาให้เปิด Application Blynk และทำการ `Create New Account` และกรอกข้อมูล `e-mail` และ `password`  
![Create New Account](https://3.bp.blogspot.com/-V7AIxt5zGdw/V2F6QbFEP8I/AAAAAAAACHI/8s_rJ0EccSk6RtI6xKNJsWnU5yTXSTAaACLcB/s640/Screenshot_20160615-221434.png)  
* จากนั้นให้คลิกที่ปุ่มเพื่อเลือก `Blynk Server` ที่เราได้สร้างขึ้น  
![button](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-button-choose-server.png)
* เมื่อคลิกที่ปุ่ม จะปรากฎรูปภาพดังต่อไปนี้
![Hostname](https://github.com/mrolarik/simple-iot/blob/master/img/blynk-image/blynk-local-app-host.jpg)
* ขั้นตอนต่อมาให้เลือก Sever เป็น `CUSTOM` และกรอกหมายเลข `ip address` ของ Blynk Server ที่ได้สร้างขึ้น
* สุดท้ายให้กดที่ปุ่ม `Sign Up` เป็นอันเสร็จสิ้นขั้นตอนการสมัครใช้ Application Blynk

