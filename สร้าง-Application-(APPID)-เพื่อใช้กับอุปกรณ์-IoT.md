## สร้าง Appliaction (APPID) เพื่อใช้กับอุปกรณ์ IOT
เมื่อ `LOG IN` เข้าสู่ NETPIE เป็นที่เรียบร้อย ขั้นตอนต่อมาคือทำการเพิ่ม `APPLICATIONS` เพื่อใช้สำหรับรับข้อมูลจากอุปกรณ์ IoT 
* การเพิ่ม `APPLICATIONS` ทำได้โดยคลิกที่เมนู `RESOURCES>APPLICATIONS`  
![app-01](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-app-05.png)

* เมื่อคลิกเลือก `APPLICATIONS` จะปรากฎหน้าจอแสดงข้อมูลจำนวนของ `applications` ที่มีอยู่ในระบบ แต่หากเป็นกรณีสมัครเข้าใช้งานใหม่ จะไม่ปรากฎจำนวนของ application 
![app-02](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-app-06.png)

* หากต้องการที่จะสร้าง `APPLICATIONS` ให้คลิกที่ปุ่ม `เครื่องหมายกากบาท`  
![app-03](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-app-07.png)

* จากนั้นระบบจะแสดงหน้าต่างป๊อปอัพ (pop up) ให้กรอกชื่อของ `APPLICATION (APPID)` โดยให้กรอกเป็นตัวอักษรและตัวเลข โดยห้ามเว้นช่องว่างและใช้เครื่องหมายพิเศษใด ๆ 
![app-04](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-app-08.png)  
จากตัวอย่างตั้งชื่อของ `APPLICATION (APPID)` ชื่อ `SFM` จากนั้นให้กดที่ปุ่ม `create` เพื่อสร้าง APPID  

* เมื่อสร้าง `APPID` เสร็จจะปรากฎรายชื่อของ `appid` ดังตัวอย่างต่อไปนี้   
![app-05](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-app-09.png)

## สร้าง Appliaction Key 
จากนั้นจะต้องสร้าง `APPLICATION KEY` เพื่อใช้เป็น `key` สำหรับตรวจสอบการรับส่งข้อมูลจากอุปกรณ์ IoT 
* โดยในส่วนของ `APPLICATION KEY` ให้คลิกที่ปุ่ม `กากบาท` จากนั้นจะมีหน้าต่าง pop up ปรากฎขึ้น  
![key-01](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-key-10.png)

* เมื่อมีหน้าต่าง pop up ปรากฎให้พิมพ์ชื่อของ `application key` และเลือก `type` ของ key โดยให้เลือก `Device Key` สุดท้ายคลิกที่ปุ่ม `CREATE` 
![key-02](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-key-11.png)

* เมื่อคลิกที่ปุ่ม `CREATE` จะปรากฎรายชื่อ `key` ในส่วนของ `APPLICATION KEY` โดยในตัวอย่างได้กำหนดชื่อของ APPLICATION KEY คือ `SFMKey`  
![key-03](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-key-12.png)

* ขั้นตอนต่อมาให้คลิกที่ `key` ชื่อ `SFMKey` ที่เพิ่งสร้าง ระบบจะแสดงรายชื่อของ `Key` และ `Secret` ซึ่งจะต้องคัดลอกข้อมูล `key` และ `secret` ไว้ใช้ในการสร้าง `Freeboards` ต่อไป    
![key-04](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-key-13.png)
