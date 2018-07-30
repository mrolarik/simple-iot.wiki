## ติดตั้งโปรแกรม Web Server
สำหรับ Linux นั้นโปรแกรมที่จำลองเว็บเซิร์ฟเวอร์มีหลายตัว เช่น SimpleHTTPServer, BaseHTTPServer, CherryPy และ Flask อ่านเพิ่มเติมได้ที่
* https://wiki.python.org/moin/WebServers
* https://opensource.com/business/16/8/top-5-open-source-web-servers 
* https://ruslanspivak.com/lsbaws-part1/
  
  
* ในกรณีนี้จะยกตัวอย่างการติดตั้ง Apache Web Server Apache ซึ่งเป็น free open source software ที่มีคนนิยมใช้กันมากในปัจจุบัน การติดตั้ง Apache Web Server มีขั้นตอนไม่ยุ่งยาก แสดงดังต่อไปนี้
1. อัพเดทระบบ Linux - Update
```
$ sudo apt-get update
``` 
2. ติดตั้ง Apache - Install
``
$ sudo apt-get install apache2
``

