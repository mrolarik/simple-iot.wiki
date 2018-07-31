ในการทำงานร่วมกับ RPi บางครั้งหากต้องการให้เครื่อง RPi ทำงานโดยอัตโนมัติหลังจากเปิดเครื่อง เช่น ต้องการให้เครื่อง RPi ทำการส่งข้อมูลเข้า Line ([Line Notify](https://github.com/mrolarik/simple-iot/wiki/การส่งข้อความ-Line-Notify-ด้วยภาษา-Python)) หรือสั่งให้เซนเซอร์ทำงาน ([PIR Sensor](https://github.com/mrolarik/simple-iot/wiki/ควบคุมการทำงาน-PIR-sensor)) ซึ่งระบบจะไม่สามารถทำงานอัตโนมัติได้หากมีการแสดงหน้าจอ Login เพื่อให้ Login เข้าสู่ระบบทุกครั้ง ทั้งนี้ เนื่องจากระบบจะทำงานหลังจากผู้ใช้งานทำการ Login เท่านั้น วิธีการแก้ไขคือการยกเลิกหน้าจอ Login ซึ่งสามารถทำได้ดังต่อไปนี้

1. เปิด Ubuntu Mate ที่เครื่อง RPi และคลิกเลือกที่เมนู `System>Control Center`
![Control Center](https://images.techhive.com/images/article/2015/03/ubuntu-mate-control-center-100572147-large.png)
2. ในกลุ่มของ Administration ให้คลิกเลือกที่ `Users and Groups` 
3. จากนั้นให้สังเกตที่ปุ่ม `Change...` ที่อยู่ในส่วนของ `Password`
![users and groups](http://ubuntuhandbook.org/wp-content/uploads/2014/05/users-groups.png)
4. ให้คลิกเลือกที่ปุ่ม radio button ตรงที่ `Don't ask for password on login` แต่เมื่อทำการ restart เครื่องขึ้นมาใหม่ ผู้ใช้งานจะไม่ต้องกรอก `password` เพื่อเข้าสู่ระบบ แต่ทั้งนี้จะยังมีหน้าต่าง popup ขึ้นมาให้เพื่อให้กด `Login`
6. จากนั้นให้แก้ไขไฟล์ `60-lightdm-gtk-greeter.conf` ซึ่งอยู่ที่ตำแหน่ง `/usr/share/lightdm/lightdm.conf.d/` โดยพิมพ์คำสั่งที่ Terminal ดังนี้
```
$ sudo nano /usr/share/lightdm/lightdm.conf.d/60-lightdm-gtk-greeter.conf
```
7. เมื่อเปิดไฟล์ขึ้นมาแล้วให้แก้ไขข้อมูลภายในไฟล์ ดังต่อไปนี้
```
[Seat:*]
#greeter-session=lightdm-gtk-greeter
autologin-user=cocobot
```
* โดยที่ `cocobot` คือ user ของเครื่อง RPi ดังนั้น `autologin-user=cocobot` จึงหมายถึง อนุญาตให้ผู้ใช้ `cocobot` เข้าสู่ระบบ Linux โดยไม่ต้อง Login
* #greeter-session=lightdm-gtk-greeter คือการ comment ไม่ให้ทำงานในส่วนของ `greeter-session` ดังนั้น ระบบจะไม่แสดง popup ให้ Login (ดังข้อ 4)

จากนั้นจึงสามารถสั่งให้ระบบ Linux ทำงานอัตโนมัติหลังจากเปิดเครื่อง เช่น สั่งให้เซ็นเซอร์ทำงาน หรือรับค่าจากเซ็นเซอร์ อ่านรายละเอียดเพิ่มเติมที่ [Automatically run a program on Linux startup](https://github.com/mrolarik/simple-iot/wiki/Automatically-run-a-program-on-Linux-startup)


### รายละเอียดเพิ่มเติม
https://ubuntu-mate.community/t/enable-automatic-login-in-ubuntu-mate-16-04-for-raspberry-pi-3/5679/4