## การติดตั้ง phpmyadmin บน Linux Ubuntu

* การใช้งาน `phpmyadmin` เริ่มต้นด้วยการติดตั้ง `apache2` โดยสามารถอ่านรายละเอียดได้จากลิงก์ [Apache Web Server](https://github.com/mrolarik/simple-iot/wiki/Apache---Web-Server)

* จากนั้นติดตั้ง `php` โดยพิมพ์คำสั่งดังต่อไปนี้
```
$ sudo apt-get install php7.0
$ sudo apt-get install php7.0-mbstring
```

* เมื่อติดตั้ง `apache2` และ `php` เสร็จเรียบร้อยจากนั้นสามารถติดตั้งฐานข้อมูล `mysql` โดยพิมพ์คำสั่ง
```
$ sudo apt-get install mysql-server
$ sudo apt-get install php7.0-mysql
```
ในขั้นตอนนี้ระบบจะให้ใส่รหัสผ่าน (password) สำหรับ user `root`  

* ขั้นตอนสุดท้ายให้ติดตั้งโปรแกรม `phpmyadmin` โดยใช้คำสั่งดังต่อไปนี้
```
$ sudo apt-get install phpmyadmin
```
จากนั้นจะมีให้เลือก `web server` ให้เลือก `apache2` และยืนยัน

* เมื่อเสร็จขั้นตอนการติดตั้ง `phpmyadmin` จากนั้นให้พิมพ์คำสั่ง ดังต่อไปนี้
```
$ sudo ln -s /usr/share/phpmyadmin/ /var/www/html/phpmyadmin
$ sudo phpenmod mbstring
```
* สุดท้ายให้ทำการ Restart เซอร์วิสของ apache โดยพิมพ์คำสั่งดังนี้
```
$ sudo service apache2 restart
```
หรือ
```
$ sudo systemctl restart apache2
```

## ทดสอบการทำงานของ phpmyadmin
* การทดสอบการทำงานของ `phpmyadmin` ให้เปิดเว็บบราวเซอร์และพิมพ์หมายเลข `ip address` แล้วตามด้วย `phpmyadmin` เช่น
```
http://192.168.1.55/phpmyadmin
```
![phpmyadmin](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-01.png)

* ข้อดีของการพิมพ์หมายเลข `ip address` ลงไปในช่อง url ก็คือสามารถที่จะเรียกจากเครื่องใดในเน็ตเวิร์กก็ได้ แต่หากใช้ `localhost/phpmyadmin` จะสามารถเรียกได้จากเครื่องที่ติดตั้งเท่านั้น


### รายละเอียดเพิ่มเติม
* https://medium.com/@sahakornb/การติดตั้ง-apache-php-mysql-phpmyadmin-บน-ubuntu-16-04-only-e6cf7b0c278a