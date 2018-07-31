### จากบทความที่ได้เขียนไว้เกี่ยวกับ

* [ควบคุมการทำงาน PIR sensor](https://github.com/mrolarik/simple-iot/wiki/ควบคุมการทำงาน-PIR-sensor)
* [การส่งข้อความ Line Notify ด้วยภาษา Python](https://github.com/mrolarik/simple-iot/wiki/การส่งข้อความ-Line-Notify-ด้วยภาษา-Python)

* ในบทความนี้จะแนะนำการประยุกต์ใช้ LINE Notify กับ PIR Sensor ซึ่งอาจนำไปปรับปรุงให้เป็นระบบการแจ้งเตือนการบุกรุกได้ในอนาคต
* ตัวอย่างโปรแกรมสามารถดาวน์โหลดได้จาก [rpi-pir-line-notify.py](https://github.com/mrolarik/simple-iot/blob/master/raspberry-pi-program/rpi-pir-line-notify.py)

```
#!/usr/local/bin/python
# -*- coding: utf-8 -*-

import requests
import RPi.GPIO as GPIO
import time
import datetime

# LINE notify
url = 'https://notify-api.line.me/api/notify'
token = 'MQxJL1wXd7e71PDUOUvFK3eYyqq4VySHQRVMfaobwiw'
headers = {'content-type':'application/x-www-form-urlencoded','Authorization':'Bearer '+token}

GPIO.setwarnings(False)
#GPIO.setmode(GPIO.BOARD)
GPIO.setmode(GPIO.BCM)

pir_sensor_pin = 17
led_pin = 4

GPIO.setup(pir_sensor_pin, GPIO.IN)    #Read output from PIR motion sensor
GPIO.setup(led_pin, GPIO.OUT)           #LED output pin

for i in range(0,3):
        GPIO.output(led_pin,True)
        #print("LED ON")
        time.sleep(1)

        GPIO.output(led_pin,False)
        #print("LED OFF")
        time.sleep(0.5)

print("Starting PIR motion sensor")

while(True):
        if(GPIO.input(pir_sensor_pin)):
                for i in range(0,2):
                        GPIO.output(led_pin, True)
                        time.sleep(1)
                        GPIO.output(led_pin, False)
                        time.sleep(0.5)

                # MSG
                dt = datetime.datetime.now().strftime("%Y-%m-%d %H:%M")
                msg = 'Motion Detected: ' + dt

                r = requests.post(url, headers=headers, data = {'message':msg})
                print r.text

                print msg
                time.sleep(3)
        time.sleep(1) #loop delay

GPIO.cleanup()
```