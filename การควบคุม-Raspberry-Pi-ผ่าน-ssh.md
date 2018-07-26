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