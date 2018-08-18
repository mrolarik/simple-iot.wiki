## เขียนโปรแกรม Python เพื่อส่งข้อมูลไปยังเซิร์ฟเวอร์ของ NETPIE

การเขียนโปรแกรมด้วยภาษา Python เพื่อส่งข้อมูลไปยัง NETPIE นั้นจะต้องติดตั้งไลบรารี่ (Library) ที่ชื่อว่า `Microgear` สามารถอ่านข้อมูลเพิ่มเติมได้จากลิงก์ [Microgear-python](https://github.com/netpieio/microgear-python) โดยวิธีการติดตั้งสามารถทำได้ดังนี้  

### ติดตั้งโปรแกรม Microgear
* สำหรับการติดตั้งไลบรารี่ของ `Microgear` สามารถทำได้โดยเปิด Terminal เพื่อพิมพ์คำสั่ง ดังต่อไปนี้
```
$ sudo pip install microgear
```
จากนั้นไลบรารี่จะถูกติดตั้งลงเครื่องคอมพิวเตอร์ มีผลลัพธ์การติดตั้งดังนี้
```
Collecting microgear
  Downloading microgear-1.1.3.zip
Collecting paho-mqtt (from microgear)
  Downloading paho-mqtt-1.1.tar.gz (41kB)
    100% |████████████████████████████████| 45kB 274kB/s 
Collecting oauth2 (from microgear)
  Downloading oauth2-1.9.0.post1-py2.py3-none-any.whl
Collecting requests (from microgear)
  Downloading requests-2.7.0-py2.py3-none-any.whl (470kB)
    100% |████████████████████████████████| 471kB 231kB/s 
Collecting httplib2 (from oauth2->microgear)
  Downloading httplib2-0.9.2.tar.gz (205kB)
    100% |████████████████████████████████| 208kB 332kB/s 
Installing collected packages: paho-mqtt, httplib2, oauth2, requests, microgear
  Running setup.py install for paho-mqtt
  Running setup.py install for httplib2
  Running setup.py install for microgear
Successfully installed httplib2-0.9.2 microgear-1.1.3 oauth2-1.9.0.post1 paho-mqtt-1.1 requests-2.7.0
```

* โดยไลบรารี่ที่ถูกติดตั้งมาพร้อมกับ `microgear` ประกอบด้วย `paho-mqtt, httplib2, oauth2, requests, microgear`

### ตัวอย่างโปรแกรม
ตัวอย่างของโปรแกรมที่ใช้สำหรับส่งข้อมูลไปยัง NETPIE สามารถเข้าไปดูได้จากลิงก์ `https://github.com/netpieio/microgear-python/blob/master/examples/basic.py`  
![example](https://github.com/mrolarik/simple-iot/blob/master/img/netpie-image/netpie-microgear-example-01.png)  

```
import microgear.client as microgear
import time
import logging

appid = <appid>
gearkey = <gearkey>
gearsecret =  <gearsecret>

microgear.create(gearkey,gearsecret,appid,{'debugmode': True})

def connection():
    logging.info("Now I am connected with netpie")

def subscription(topic,message):
    logging.info(topic+" "+message)

def disconnect():
    logging.debug("disconnect is work")

microgear.setalias("doraemon")
microgear.on_connect = connection
microgear.on_message = subscription
microgear.on_disconnect = disconnect
microgear.subscribe("/mails")
microgear.connect(False)

while True:
	if(microgear.connected):
		microgear.chat("doraemon","Hello world."+str(int(time.time())))
time.sleep(3)
```
* สิ่งที่สำคัญที่จะทำให้ NETPIE รับและแสดงผลข้อมูลในส่วนของ Freeboards ได้ถูกต้องคือ
```
appid = <appid>
gearkey = <gearkey>
gearsecret =  <gearsecret>
```
* โดย `appid, gearkey, gearsecret` ดูได้จากในส่วนของ `applications` โดยเปิดเว็บไซต์ NETPIE และเลือกที่เมนู `RESOURCES>APPLICATIONS` จากนั้นเลือก Application ที่ต้องการใช้งาน และคลิกที่ `key` ที่กำหนดไว้
* สามารถอ่านรายละเอียดเพิ่มเติมได้จากลิงก์ [สร้าง Application (APPID) เพื่อใช้กับอุปกรณ์ IoT](https://github.com/mrolarik/simple-iot/wiki/สร้าง-Application-(APPID)-เพื่อใช้กับอุปกรณ์-IoT)

### ทดสอบเขียนโปรแกรมเพื่อใช้ส่งข้อมูลไป NETPIE


### การรันโปรแกรมเพื่อส่งข้อมูลไปยังเซิร์ฟเวอร์ของ NETPIE


## การสร้างบานหน้าต่าง (ADD PANE) เพื่อแสดงข้อมูล