## การติดตั้งโปรแกรม `Virtual Box` บนเครื่อง Mac 

* เริ่มต้นจากดาวน์โหลดไฟล์โปรแกรมจากเว็บไซต์ `https://virtualbox.org`
![virtual-box-website](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-01.png)  
* จากนั้นให้เลื่อนลงมาเพื่อหา`OS X hosts` และคลิกเพื่อดาวน์โหลด (Download) โปรแกรม
![OS X hosts](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-02.png)  
*  เมื่อดาวน์โหลดเสร็จจะได้ไฟล์ `VirtualBox-<newversion>-OSX.dmg` โดย <newversion> จะเป็นเวอร์ชันที่ดาวน์โหลด ซึ่งไฟล์ที่สามารถติดตั้งได้บนเครื่อง Mac จะเป็นไฟล์นามสกุล `.dmg`  
![download dmg](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-03.png)  

* จากนั้นให้ดับเบิ้ลคลิกที่ไฟล์ `.dmg` ของโปรแกรม `virtual box` จะปรากฏหน้าต่างดังตัวอย่างต่อไปนี้  
![install dmg](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-05.png)  
![file dmg](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-06.png)  
* เมื่อปรากฏหน้าจอดังตัวอย่าง ให้ดับเบิ้ลคลิกที่ `VirtualBox.pkg` เพื่อติดตั้งโปรแกรม 
* จากนั้นจะแสดงหน้าต่างการติดตั้งโปรแกรม ให้คลิกที่ปุ่ม `continue`   
![continue](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-07.png)  
![introduction](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-08.png)  
* โปรแกรมจะถามที่อยู่ของโปรแกรมที่จะทำการติดตั้ง ในส่วนนี้ไม่ต้องเปลี่ยน และให้กดที่ปุ่ม `install` เพื่อติดตั้งโปรแกรมไว้ในตำแหน่งที่โปรแกรมได้กำหนดไว้  
![location](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-09.png)  
* จากนั้น `Mac` จะแสดงหน้าต่างเพื่อให้ป้อนรหัสผ่าน `Password` ของเครื่อง Mac ที่ใช้งานอยู่  
![Mac Password](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-10.png)  
* เนื่องจาก Mac จะไม่อนุญาตให้ติดตั้งโปรแกรมที่ดาวน์โหลดมาจากแหล่งอื่น ที่ไม่ใช่จาก `App Store` การติดตั้งโปรแกรม Virtual Box จึงล้มเหลว (Failed)
![Mac Password](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-13.png)  
![block](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-11.png)   
* จะปรากฎหน้าจอ `System Extension Blocked` ดังรูปภาพข้างต้น  
* ให้คลิกเลือกที่ปุ่ม `Open Security preferences` เพื่อเข้าไปกำหนดสิทธิในการติดตั้งโปรแกรมที่โหลดมาจากแหล่งอื่น  
![file dmg](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-12.png)  
* จากหน้าจอข้างต้นให้กดที่ปุ่ม `allow` เพื่ออนุญาตให้ Mac สามารถติดตั้งโปรแกรมจากแหล่งอื่น ๆ ได้
* ขั้นตอนต่อมา ให้ดับเบิ้ลคลิกที่ไฟล์ `.dmg` เพื่อติดตั้งโปรแกรม Virtual Box อีกครั้ง  
![install dmg](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-14.png)  
* เมื่อติดตั้งเสร็จจะปรากฎหน้าจอดังต่อไปนี้  
![install หีแแำหห](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-install-on-mac/virtual-box-15.png)  

## การเรียกใช้โปรแกรม Virtual Box