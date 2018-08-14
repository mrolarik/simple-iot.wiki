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

## อธิบายโปรแกรม
```
include <ESP8266WiFi.h>
include <IoTtweet.h>
```
* คือการเรียกใช้ Library ของ ESP8266 และ IoTtweet  

```
float data0, data1, data2, data3;
String private_tweet = "Hello World";
String public_tweet = "I am Internet of Things";
```
* คือการส่งข้อมูลไปยัง IoTtweet เพื่อแสดงใน dashboard 
* โดยข้อมูลตัวเลข (float) ที่ส่งไปสามารถส่งไปได้สูงสุด 4 ตัว คือ data0 ถึง data 3  

```
void loop() {
  data0 = random(20,80);
  data1 = random(30,70);
  data2 = random(40,60);
  data4 = random(50,50);

  String response = myiot.WriteDashboard(userid,key,data0,data1,data2,data3,private_tweet,public_tweet);
  Serial.println(response);

  delay(15000);
}
```
  
จากตัวอย่าง
```
  data0 = random(20,80);
  data1 = random(30,70);
  data2 = random(40,60);
  data4 = random(50,50);
```
* เป็นการสุ่มตัวเลขที่จะส่งไปยังเว็บไซต์ IoTtweet โดยส่งไปได้สูงสุด 4 จำนวน  
  
```
  String response = myiot.WriteDashboard(userid,key,data0,data1,data2,data3,private_tweet,public_tweet);
```
* คือการส่งข้อมูลไปยังเว็บ IoTtweet เพื่อนำไปแสดงใน dashboard  

## Verify และ Upload

* จากตัวอย่างโปรแกรมข้างต้น เมื่อกำหนด `userid`, `key`, `ssid`, `password` เสร็จเรียบร้อยให้กดที่ปุ่ม `Verify` เพื่อตรวจสอบข้อผิดพลาด (Error) ที่อาจจะเกิดขึ้น  
* จากนั้นให้เชื่อมต่อ `NodeMcu` เข้ากับเครื่องคอมพิวเตอร์ และกดที่ปุ่ม `Upload` เพื่ออัพโหลดโปรแกรมเข้าไปยัง `NodeMCU` รอจนกระทั่งจะโหลดครบ 100%

## สร้าง dashboard ในเว็บ IoTtweet  
*    
![dashboard1](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-dashboard-01.png)   
*    
![dashboard2](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-dashboard-02.png)
*    
![dashboard3](https://github.com/mrolarik/simple-iot/blob/master/img/iottweet-image/iottweet-dashboard-03.png)

