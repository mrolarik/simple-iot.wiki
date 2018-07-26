* เมื่อติดตั้ง Ubuntu Mate เป็นที่เรียบร้อยจะยังไม่สามารถ ssh เข้าไปเพื่อสั่งให้ Raspberry Pi ทำงานได้ จะต้องติดตั้งโปรแกรม OpenSSH Server เสียก่อน
* รายละเอียดการติดตั้งสามารถดูได้จากเว็บไซต์: https://help.ubuntu.com/lts/serverguide/openssh-server.html.en

## การติดตั้ง OpenSSH Server
* เชื่อมต่อ Raspberry Pi เข้ากับจอคอมพิวเตอร์ผ่านสาย HDMI  
* เชื่อมต่ออินเทอร์เน็ต เพราะการติดตั้งทุกโปรแกรมจะต้องติดตั้งผ่านระบบอินเทอร์เน็ต  
* เปิดโปรแกรม Terminal หรือใช้คีย์ลัด **ctrl+alt+T** เพื่อเปิด Terminal
* พิมพ์คำสั่งต่อไปนี้เพื่อติดตั้งโปรแกรม OpenSSH Server
```
$ sudo apt-get install openssh-server
```
![openssh-server](https://github.com/mrolarik/simple-iot/blob/master/img/openssh-server.png)

* เมื่อติดตั้งเสร็จเรียบร้อยให้ค้นหา ip address ของ Raspberry Pi โดยพิมพ์คำสั่ง
```
$ ifconfig
```
* เมื่อได้หมายเลข ip address สมมุติได้หมายเลข **10.152.14.1**
* จากนั้นให้พิมพ์คำสั่ง
```
$ ssh <user>@10.152.14.1
```
* โดย <user> ให้เปลี่ยนตาม user ที่ใช้ในการ login เข้า Raspberry Pi
* จากนั้นระบบจะให้กรอกรหัสผ่าน (password) หากผ่านก็จะสามารถเข้าสู่ระบบของ Raspberry Pi ได้
* เมื่อ Login เข้าระบบได้ จะปรากฎหน้าจอดังตัวอย่างต่อไปนี้  
  
![ssh-raspberry-pi](https://github.com/mrolarik/simple-iot/blob/master/img/ssh-raspberry-pi.png)
* จากตัวอย่างข้างต้น user ที่ใช้ Login คือ **cocobot**
  
## แก้ไขปัญหาในกรณีที่เกิด error 

### connection refused
```
ssh: connect to host x.x.x.x port 22: connection refused
```
* อาจเนื่องจาก host ยังมีสถานะเป็น stop คือยังไม่ได้เปิดให้ทำงาน
* สามารถแก้ไขปัญหาได้โดย ตรวจสอบสถานะของ host (เปิด Terminal ที่เครื่อง Raspberry Pi)
```
$ sudo service ssh status
```
* หากสถานะเป็น stop สามารถใช้คำสั่งต่อไปนี้เพื่อเปิดให้ ssh ทำงาน
```
$ sudo service ssh start
```
ที่มา : https://ubuntuforums.org/showthread.php?t=2203457

