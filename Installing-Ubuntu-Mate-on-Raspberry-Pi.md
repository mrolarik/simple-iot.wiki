## ติดตั้ง Ubuntu Mate ใน Raspberry Pi

* นำ SD Card ที่ติดตั้ง Ubuntu Mate ด้วยโปรแกรม applePi-Baker มาเสียบที่ Raspberry Pi 
* เสียบสาย HDMI จาก Raspberry Pi ไปยังจอคอมพิวเตอร์ หรือจอโทรทัศน์
* ใช้ Keyboard และ Mouse ที่เป็น usb เสียบเข้าที่ Raspberry Pi
* เสียบปลั๊กเข้าทางช่อง micro usb เพื่อจ่ายไฟให้กับ Raspberry Pi  
![Pi](https://github.com/mrolarik/simple-iot/blob/master/img/pi-01.jpg)  

![Pi](https://github.com/mrolarik/simple-iot/blob/master/img/pi-02.jpg)  

* เมื่อเสียบปลั๊กให้กับ Raspberry Pi ระบบจะทำการติดตั้ง Ubuntu Mate ให้ทำตามขั้นตอนจนเสร็จสิ้น  
![Ubuntu Mate](https://github.com/mrolarik/simple-iot/blob/master/img/ubuntu-mate-01.jpg)  

![Ubuntu Mate](https://github.com/mrolarik/simple-iot/blob/master/img/ubuntu-mate-02.jpg)  

* เมื่อติดตั้งเสร็จเรียบร้อย จากนั้นให้เปิด Ubuntu Mate เพื่อเชื่อมต่ออินเทอร์เน็ตและทำการ update ระบบให้เป็นปัจจุบัน  
![Ubuntu-Mate](https://github.com/mrolarik/simple-iot/blob/master/img/ubuntu-mate-03.jpg)  

## วิธีการอัพเดทระบบ Linux   
* สำหรับการอัพเดท Unubtu Mate สามารถทำได้โดยเปิด Terminal และพิมพ์คำสั่ง  
$ sudo apt-get update  
$ sudo apt-get upgrade  