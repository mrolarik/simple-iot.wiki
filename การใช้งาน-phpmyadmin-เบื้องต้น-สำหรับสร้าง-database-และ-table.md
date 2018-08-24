* การเข้าใช้งาน `phpmyadmin` ทำได้โดยเปิดเว็บบราวเซอร์และพิมพ์ลงไปที่ช่อง url โดยพิมพ์ `ip address` และตามด้วย `phpmyadmin`  
* หากไม่ทราบหมายเลข `ip address` ให้เปิด Terminal (ctrl+alt+t) และพิมพ์คำสั่ง `$ ifconfig` เพื่อแสดงหมายเลข ip address  
* เมื่อพิมพ์ลงไปในช่อง url เช่น `http://192.168.1.55/phpmyadmin` และไม่พบข้อผิดพลาด จะปรากฎหน้าจอการทำงานของ `phpmyadmin` ดังตัวอย่าง  
* จากนั้นให้กรอก `username` และ `password` ที่ได้กำหนดไว้ในขั้นตอนการติดตั้ง และคลิกที่ปุ่ม `Go` เพื่อเข้าสู่การทำงาน      
![phpmyadmin1](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-01.png)

* เมื่อ Long in สำเร็จจะปรากฎหน้าจอดังตัวอย่างต่อไปนี้     
![phpmyadmin2](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-02.png)
* จากตัวอย่างข้างต้น สามารถเพิ่ม `database` เพิ่ม `User accounts` และทำงานต่าง ๆ เกี่ยวกับฐานข้อมูลได้  

* จากรูปภาพข้างต้น เมื่อคลิกที่ `New` ระบบจะปรากฎหน้าต่างเพื่อให้สร้างฐานข้อมูลตัวใหม่ (Create database) 
* จากนั้นกรอกที่ช่อง `Database name` และคลิกที่ปุ่ม `Create`    
![phpmyadmin3](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-03.png)

* ระบบจะให้สร้างตาราง (Create table) ให้พิมพ์ชื่อตารางลงไปในช่อง `Name` และกำหนดจำนวนของ columns ซึ่งก็คือ `attribute` เมื่อกำหนดเสร็จเรียบร้อยให้คลิกที่ปุ่ม `Go`   
![phpmyadmin4](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-04.png)

* จากนั้นจะปรากฎตัวอย่างดังหน้าจอต่อไปนี้    
![phpmyadmin5](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-05.png)

* หากต้องการที่จะเพิ่มข้อมูลให้สังเกตที่เมนูและเลือกที่ `Insert` เพื่อเพิ่มข้อมูลลงไปในตารางที่ได้สร้างขึ้น    
![phpmyadmin6](https://github.com/mrolarik/simple-iot/blob/master/img/phpmyadmin-image/phpmyadmin-06.png)

* จากตัวอย่าง ทำการสร้างฐานข้อมูลชื่อ `iot_device` โดยมีจำนวน 1 ตารางคือ `iot` ซึ่งในตาราง iot ประกอบด้วย 3 attribute (iot_name, iot_value1, iot_value2) 
* ขั้นตอนต่อไปจึงสามารถเขียนโปรแกรมเมื่อติดต่อฐานข้อมูล และเพิ่มลบแก้ไขข้อมูล

### หมายเหตุ
* หากไม่สามารถ `Login` ผ่านหน้า `phpmyadmin` ด้วย `root` user อาจเนื่องมาจาก `mysql` ยังไม่ได้กำหนด `password` ดังนั้นให้พิมพ์คำสั่ง `$ mysql -u root -p` เพื่อกำหนดรหัสผ่านให้กับ `root` จากนั้นให้ลอง `Login` ผ่านหน้าเว็บ phpmyadmin อีกครั้ง