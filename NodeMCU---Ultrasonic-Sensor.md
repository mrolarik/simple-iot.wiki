* การต่อ Ultrasonic Sensor เข้ากับ NodeMCU แสดงดังรูป
![NodeMCU-Ultrasonic](https://hackster.imgix.net/uploads/attachments/289333/mcuhcsr_IdZ5e9SSH4.png?auto=compress%2Cformat&w=900&h=675&fit=min)
ที่มา https://www.hackster.io/mpho_mphego/automated-standup-desk-640adf
โดย
```
* VCC --> ไปที่ VU บน NodeMCU
* Trig --> ไปที่ D5 หรือ GPIO 14
* Echo --> ไปที่ D6 หรือ GPIO 12
* GND --> ไปที่ GND/G
```
### ตัวอย่างโปรแกรมควบคุม NodeMCU
* เปิดโปรแกรม `Arduino IDE` และพิมพ์โค้ดดังต่อไปนี้
```
in progress
```
* เมื่อเขียนโปรแกรมข้างต้นเสร็จเรียบร้อยให้ทดสอบโดยการกดที่ปุ่ม `verify` 
* หากไม่พบข้อผิดพลาดใด ๆ ให้กดที่ปุ่ม `upload` เพื่อ upload โปรแกรมเข้า NodeMCU
* จากนั้นเปิด `Serial Monitor` เพื่อตรวจสอบการเชื่อมต่อ
<รูป serial monitor>
* จาก `Serial Monitor` จะปรากฏหมายเลข `ip address` ของ NodeMCU ในกรณีนี้จะใช้เป็น Web Server

### แสดงตัวอย่างหน้าเว็บไซต์
* ขั้นตอนต่อมา ให้เปิดเว็บบราวเซอร์ เช่น firefox, chrome และ safari และพิมพ์ `ip address` ที่ได้จากขั้นตอนก่อนหน้า
![Web Server](https://github.com/mrolarik/simple-iot/blob/master/img/cocokit-image/NodeMCU-Ultrasonic-Web.png)
* เว็บบราวเซอร์จะแสดงข้อมูลระยะห่างที่ส่งมาจาก Ultrasonic Sensor
* หากต้องการที่จะวัดระยะห่างให้กด `F5` หรือทำการ `Refresh` เว็บบราวเซอร์ ค่าใหม่จาก `Ultrasonic sensor` จึงจะถูกส่งมาแสดงในหน้าเว็บบราวเซอร์

### วีดีโอแสดงวิธีการทำงานเพื่อแสดงค่าจาก Ultrasonic ผ่านทางเว็บไซต์
[![Ultrasonic](http://img.youtube.com/vi/yH2IsN09js0/0.jpg)](http://www.youtube.com/watch?v=yH2IsN09js0 "Web Server")  
คลิกที่รูปเพื่อดูวีดีโอ

### รายละเอียดเพิ่มเติม
* http://tridenttd-iot.blogspot.com/2016/02/wittynode-esp8266-ultrasonic-sensor-hc.html
* https://www.hackster.io/mpho_mphego/automated-standup-desk-640adf