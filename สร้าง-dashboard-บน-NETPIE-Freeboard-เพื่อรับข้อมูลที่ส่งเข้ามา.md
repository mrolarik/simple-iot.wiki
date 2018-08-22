การสร้าง dashboard สามารถอ่านเพิ่มเติมได้ที่บทความ
* [สร้าง Freeboards สำหรับแสดงผลแบบ dashboard](https://github.com/mrolarik/simple-iot/wiki/สร้าง-Freeboards-สำหรับแสดงผลแบบ-dashboard)
* [การสร้าง dashboard เพื่อแสดงข้อมูล](https://github.com/mrolarik/simple-iot/wiki/การสร้าง-dashboard-เพื่อแสดงข้อมูล)

## ตัวอย่าง dashboard ที่ใช้แสดงสถานะของเครื่อง Server

![server status](https://raw.githubusercontent.com/mrolarik/simple-iot/master/img/netpie-image/netpie-example-01-image/netpie-server-info-01.png)

## ข้อมูลที่ส่งมาจากโปรแกรม Python

ลักษณะของข้อมูลที่ถูกส่งจากโปรแกรม Python มายังเซิร์ฟเวอร์ของ NETPIE มีลักษณะดังนี้
```
0,15,3,226,14:39:19 up 17 days-14:08-0 users-load average: 0.00-0.00-0.00
```

จากลักษณะของข้อมูลข้างต้น ข้อมูลแต่ละชุดได้แยกกันด้วยเครื่องหมายคอมม่า (,) ดังนั้นหากเขียนโปรแกรมภาษา Python เพื่อแยกข้อมูลออกมาใช้งานสามารถทำได้โดย
```
msg = '0,15,3,226,14:39:19 up 17 days-14:08-0 users-load average: 0.00-0.00-0.00'
msg = msg.split(',')
print(msg)
```

จากคำสั่งข้างต้น ข้อมูลจะถูกเก็บลงไปใน `list` ผลลัพธ์ที่ได้แบ่งเป็น 5 ค่าข้อมูล (Value) คือ
```
['0', '15', '3', '226', '14:39:19 up 17 days-14:08-0 users-load average: 0.00-0.00-0.00']
```
โดย
* msg[0] คือ `cpu usage`
* msg[1] คือ `total memomy`
* msg[2] คือ `used memory`
* msg[3] คือ `running process`
* msg[4] คือ `uptime`




