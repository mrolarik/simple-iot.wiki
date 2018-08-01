**MQTT** (Message Queue Telemetry Transport) เป็นโปรโตคอล (Protocol) เพื่อใช้สำหรับ Internet of Things (IoT) โดยเฉพาะซึ่งเป็นโปรโตคอลที่ทำงานแบบ machine-to-machine (M2M) ซึ่งออกแบบมาเพื่อให้รับส่งข้อความ/ข้อมูล (Messaging Transport) ระหว่าง Server และ Client โดยผ่านตัวกลางซึ่งเรียกว่า MQTT Broker เพื่อให้สามารถ Publish และ Subscribe ข้อความ/ข้อมูล ระหว่างกัน

## ลักษณะการทำงานของ MQTT
![MQTT](https://github.com/mrolarik/simple-iot/blob/master/img/mqtt-diagram.png)
ที่มา [https://www.segger.com/products/connectivity/embosip/add-ons/mqtt-client/]
* จากรูปภาพ Server จะทำการ publish ข้อมูลผ่าน MQTT Broker เพื่อให้ Client สามารถ Subscribe เพื่อใช้ข้อมูลหรือส่งข้อมูลผ่านไปยัง Server

## การติดตั้งโปรแกรม mosquitto - MQTT broker
อ่านรายละเอียดเพิ่มเติมจากเว็บไซต์ https://mosquitto.org/
* การติดตั้งทำได้โดย
```
$ sudo apt-get install mosquitto mosquitto-clients
```

## การติดตั้งโปรแกรม paho-mqtt

การติดตั้ง Paho MQTT สามารถติดตั้งผ่าน `pip` โดยพิมพ์คำสั่งดังต่อไปนี้
```
$ sudo pip install paho-mqtt
```
ผลลัพธ์ที่ได้จากการติดตั้ง
```
Collecting paho-mqtt
  Downloading https://files.pythonhosted.org/packages/2a/5f/cf14b8f9f8ed1891cda893a2a7d1d6fa23de2a9fb4832f05cef02b79d01f/paho-mqtt-1.3.1.tar.gz (80kB)
    100% |████████████████████████████████| 81kB 764kB/s 
Installing collected packages: paho-mqtt
  Running setup.py install for paho-mqtt ... done
Successfully installed paho-mqtt-1.3.1
```

เมื่อติดตั้งเสร็จเรียบร้อยสามารถทดสอบการทำงาน ดังต่อไปนี้
```
$ python
>>> import paho.mqtt
>>>
```
* หากการติดตั้งสมบูรณ์ จะไม่ปรากฎข้อความใด ๆ หลังจากที่อิมพอร์ท `paho.mqtt`
* การติดตั้ง `paho mqtt` สามารถอ่านรายละเอียดได้จากเว็บ https://pypi.org/project/paho-mqtt/

## install mosquitto
* http://playground.cmmakerclub.com/2016/11/iot/set-up-mqtt-broker-raspberry-pi-for-internet-of-things-iot/
* http://www.it.kmitl.ac.th/~panwit/IoT002.pdf
* https://medium.com/@erinus/mosquitto-paho-mqtt-python-29cadb6f8f5c
