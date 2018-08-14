## การติดตั้ง Library IoTtweet
* เริ่มต้นใช้งาน IoTtweet ในโปรแกรม `Arduino` จะต้องติดตั้งไลบรารี่ (Library) ของ IoTtweet โดยเข้าไปที่เมนู `Sketch > Include Library > Manage Libraries...`  
![Manage Libraries](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-01.png)  
* จากนั้นจะปรากฎหน้าต่าง `Library Manager` ให้พิมพ์ `iottweet` เพื่อค้นหา Library และติดตั้ง  
* ในกรณีนี้ได้ติดตั้งเฉพาะ `IoTtweet` เนื่องจากทดสอบด้วยการใช้ `NodeMCU` ซึ่งเป็น `ESP8266`   
![Library Manager](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-02.png)  

## ดาวน์โหลด Library ArduinoJson  
* จากนั้นให้เข้าไปที่เว็บไซต์ `github` โดยพิมพ์ URL ดังนี้ `https://github.com/bblanchon/ArduinoJson`  
![github ArduinoJson](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-06.png)  
* สามารถคลิกเข้าไปที่ `src` เพื่อหาไฟล์ `ArduinoJson.h`, `ArduinoJson.hpp` และโฟลเดอร์ `ArduinoJson` ไฟล์ทั้งหมดนี้จำเป็นต้องใช้ในการทำงานของ IoTtweet  
![ArduinoJson](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-05.png)  
* จากนั้นให้กลับไปที่หน้า `https://github.com/bblanchon/ArduinoJson` และคลิกที่ปุ่ม `Clone or download` จะปรากฎหน้าต่างป๊อปอัพให้คลิกที่ปุ่ม `Download ZIP` เพื่อโหลดโปรแกรมทั้งหมดลงไว้ในเครื่องคอมพิวเตอร์  
![ArduinoJson](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-07.png)  
* เมื่อโหลดเสร็จเรียบร้อยให้เข้าไปคัดลอก (Copy) ไฟล์และโฟลเดอร์ `ArduinoJson.h`, `ArduinoJson.hpp` และ `ArduinoJson`  
![ArduinoJson Files](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-08.png)
* ให้คัดลอกไฟล์ทั้งหมดไปไว้ที่โฟลเดอร์ `Arduino/libraries/IoTtweet/src` ดังตัวอย่างต่อไปนี้     
![Add Libraries](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-08.png)
* จากนั้นจึงจะสามารถใช้งานไลบรารี่ของ IoTtweet ได้โดยไม่มีข้อผิดพลาด (Error) เกิดขึ้น

## การเรียกใช้ตัวอย่างการส่งข้อมูลไปยัง IoTtweet  
* สามารถเรียกดูตัวอย่างการใช้งาน `IoTtweet` ได้โดยเปิดโปรแกรม `Arduino` และเลือกที่เมนู `File>Examples/IoTtweet>WriteToDashboard` โดยอย่างดังกล่าวแสดงการส่งข้อมูลไปยังเว็บ IoTtweet  
![Example IoTtweet](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-03.png)  
* จากนั้นโปรแกรมจะแสดงตัวอย่างของการใช้งานของ IoTtweet  
![Example file](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-04.png)   