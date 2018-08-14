* การส่งข้อมูลจาก NodeMCU ไปยัง IoTtweet เพื่อนำไปแสดงใน dashboard สามารถทำได้โดยเปิดโปรแกรม `Arduino` และเปิดตัวอย่างของ IoTtweet โดยเลือกที่เมนู `File>Examples>IoTtweet>WriteToDashboard`  
![example](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-03.png)  
* จากนั้นจะปรากฎตัวอย่างของโปรแกรม ดังนี้  
![IoTtweet example](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-04.png)  
* ขั้นตอนต่อไปคือเปลี่ยน `userid`, `key`, `ssid`, `password` 
โดย
* `userid` คือ ตัวเลข 6 หลักที่ได้มาจากการสมัครสมาชิกจากเว็บไซต์ IoTtweet 
* `key` คือ รหัสที่ได้จากการสร้าง `Device` ใหม่
* `ssid` คือ ชื่อของ router ที่จะใช้งาน
* `password` คือ รหัสผ่านของ router ที่จะใช้งาน
การสมัครเพื่อขอ `userid` และ `key` สามารถอ่านเพิ่มเติมได้จากลิงก์ [IoTtweet UserID and Key](https://github.com/mrolarik/simple-iot/wiki/IoTtweet-Signup)