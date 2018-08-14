* การสมัครสมาชิก IoTtweet สามารถเข้าไปที่เว็บไซต์ `https://www.iottweet.com` จากนั้นให้คลิกที่เมนู **SIGN UP** เพื่อเข้าสู่หน้าสมัครสมาชิก  
* ในหน้าสมัครสมาชิกให้กรอกข้อมูลให้ครบถ้วน ได้แก่ Username, Password, Confirm Password, Name และ Email จากนั้นให้เลือกคลิกที่ `i'm not a robot` และสุดท้ายให้คลิกที่ปุ่ม `Create account`  
![iottweet1](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-web-01.png)
* จากนั้นจะมีข้อความส่งเข้าไปยังอีเมล์ที่ได้สมัครไว้ ให้คลิกที่ `ACTIVATE HERE` เพื่อยืนยันการใช้งาน IoTtweet
![iottweet2](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-web-02.png)
* เมื่อคลิกที่ `ACTIVATE HERE` ระบบจะเปิดเว็บบราวเซอร์และเข้าสู่ระบบให้ 
* สิ่งที่ต้องนำไปใช้ในการเชื่อมต่อระหว่าง `NodeMCU` หรือ `Raspberry Pi` กับเว็บไซต์ IoTtweet อย่างแรกคือ **UserID** ซึ่งเป็นตัวเลขทั้งหมด 6 จำนวน  
![iottweet3](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-web-03.png)
* ในกรณีที่เคยสร้าง dashboard ไว้แล้ว และเมื่อคลิกที่เมนู `DASHBOARD` จะปรากฎหน้าจอ dashboard ที่แสดงข้อมูลที่ส่งมาจากอุปกรณ์ IoT  
* หากเป็น `UserID` ใหม่ที่เพิ่งสมัครจะไม่ปรากฎในส่วนนี้  
* ให้คลิกที่ปุ่ม `My IoT garage` เพื่อเข้าไปยังหน้าที่ลงทะเบียน (Register) อุปกรณ์ IOT โดยจะสามารถสร้างได้สูงสุด 10 อุปกรณ์ (Device)   
![iottweet4](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-web-04.png)
* ในกรณีที่มีอุปกรณ์อยู่แล้วจะปรากฎรายชื่อของอุปกรณ์พร้อมทั้ง `Keys` ที่จะใช้เชื่อมต่ออุปกรณ์ IoT กับเว็บไซต์ IoTtweet 
* ดังนั้น ผู้ใช้งานจะต้องใช้ `UserID` และ `Keys` เพื่อเชื่อมต่ออุปกรณ์กับเว็บไซต์ IoTtweet   
![iottweet5](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-web-05.png)
* หากต้องการเพิ่มอุปกรณ์ใหม่เข้าไปใช้งานให้เลื่อนลงมาด้านล่างสุด จะพบกับฟอร์มให้กรอกข้อมูล `Add your IoT device` พร้อมกับให้กรอกข้อมูล 2 ส่วน ได้แก่ `Input your Thingname` ซึ่งให้กรอกชื่อเรียกอุปกรณ์ IoT และ `IoT model` คืออุปกรณ์ IoT ที่ใช้งาน เช่น NodeMCU หรือ Raspberry Pi และระบบจะสร้าง `Keys` ให้อัตโนมัติ สุดท้ายกดที่ปุ่ม `Add` เพื่อเพิ่มอุปกรณ์  
![iottweet5](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-web-06.png)
