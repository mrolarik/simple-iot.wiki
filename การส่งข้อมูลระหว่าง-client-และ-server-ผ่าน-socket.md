ตัวอย่างจำลอง **การส่งข้อมูลระหว่าง client และ server ผ่าน socket** สามารถทำได้โดย

## โปรแกรมฝั่ง Server
* เริ่มต้นที่สร้างไฟล์ภาษา Python ชื่อ **server.py** ไว้ในโฟลเดอร์ที่ต้องการ
* โปรแกรมการทำงานในฝั่งของ Server มีดังต่อไปนี้
```
#-----------server.py-------------
import socket
import io

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
host = ''     # ip server
port = 12345  # define any number
s.bind((host, port))
s.listen(5)

while True:
    file = io.open("rpi.log", "a+")

    conn, addr = s.accept()
    print("Getting connection from", addr)
    conn.send("Server MSG: Thank you for connecting")
    client_msg = conn.recv(1024)

    print(client_msg)

    #file.write(client_msg+'\n')
    file.write(unicode(client_msg)+'\n')
    file.close()

conn.close()
```
* โปรแกรมจะรอรับการเชื่อมต่อกับ Client เพื่อรับค่า เช่น ค่าจากเซนเซอร์ต่าง ๆ จาก RPi
* โปรแกรมจะยังไม่แสดงข้อความใด ๆ จนกว่าเครื่อง Client เชื่อมต่อเข้ามา
* เมื่อเชื่อมต่อกับ Client เสร็จเรียบร้อย Client จะส่งข้อมูลจากเซนเซอร์ และหมายเลขประจำเครื่อง RPi 
* จากนั้นจะบันทึกข้อมูลเก็บไว้ในไฟล์ชื่อ `rpi.log`
```
file = io.open("rpi.log", "a+")
```


## โปรแกรมฝั่ง Client

```
#-----------rpi-client-01.py-------------
import time
import datetime
import socket

rpi_token_number = '#RPi123 '

while(True):
    s = socket.socket()
    host = ''      # ip server
    port = 12345   # port to connect

    s.connect((host, port))
    print(s.recv(1024))     # message from server

    dt = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    msg = 'client msg: ' + rpi_token_number + dt 

    print("sending: ", msg)

    s.send(str(msg))        # message to server
    s.close()
    time.sleep(3)
```
* โปรแกรมจะส่งข้อมูลไปยัง Server โดยอ้างอิงจากหมายเลข ip ที่กำหนดไว้ในตัวแปร `host` 
* เมื่อเชื่อมต่อกับ Server เสร็จเรียบร้อย Client จะส่งข้อมูลจากเซนเซอร์ และหมายเลขประจำเครื่อง RPi 
* สามารถระบุหมายเลขประจำเครื่อง RPi จากตัวแปรดังต่อไปนี้
```
rpi_token_number = '#RPi123 '
```
* ในที่นี้ระบุให้ rpi_token_number = '#RPi123' 
* ดังนั้น หากมี Client หลายตัว ให้เปลี่ยนหมายเลข `rpi_token_number` อย่าให้ซ้ำกัน เนื่องจากจะมีผลต่อการ query ข้อมูลไปใช้งาน

จากตัวอย่าง ข้อมูลที่ส่งออกไปประกอบด้วย
* rpi_token_number = หมายเลขประจำเครื่อง Client
* dt = date/time

## การทำงานของโปรแกรม socket

### ฝั่ง Server

1. เริ่มต้นจากทางฝั่ง Server ให้พิมพ์คำสั่งดังต่อไปนี้ 
```
$ python server.py
```
* เมื่อพิมพ์คำสั่ง `python server.py` โปรแกรมจะรอจนกว่าจะมีสัญญาณจากฝั่ง Client 
* ตัวอย่างหน้าจอการทำงานของฝั่ง Server ในกรณีที่ยังไม่มีสัญญาณจาก Client  
![Server-Waiting](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-01-server-waiting.png)
2. หากมีสัญญาณจาก Client โปรแกรมทางฝั่ง Server จะเริ่มทำงาน ดังรูปภาพต่อไปนี้
![Server-Working](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-01-server.png)
3. เมื่อโปรแกรมฝั่ง Server ทำงานสมบูรณ์ และไม่พบ Error ใด ๆ โปรแกรมจะบันทึกข้อมูลลงไปยังไฟล์ `rpi.log`
![log file](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-04-server-log-file.png)
* โดยใน rpi.log ไฟล์นั้นสามารถแยกข้อมูลตามหมายเลข #RPi

### ฝั่ง Client

4. จากนั้นทางฝั่ง Client ให้พิมพ์คำสั่ง ดังต่อไปนี้
```
$ python rpi-client-01.py
```
5. หากโปรแกรมฝั่ง Client ทำงาน จะปรากฎข้อความ และทำการส่งข้อมูลไปยังฝั่ง Server
![Client-Sending Data](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-03-client-sending-data.png)
6. หากโปรแกรมฝั่ง Server ยังไม่ได้ทำงาน จะขึ้นห้าจอ Error ทางฝั่งของ Client
![Client-Error](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-02-client-error.png)
* หากพบปัญหาดังกล่าว ให้กลับไปรันโปรแกรมที่ฝั่ง Server
 
## ข้อดีของโปรแกรม Socket
* โปรแกรมทางฝั่ง Client สามารถมีจำนวนเท่าไหร่ก็ได้ แค่เพียงจะต้องกำหนดหมายเลข ip address ของเครื่อง Server และ port ที่เชื่อมต่อให้ถูกต้อง 
* ตัวอย่างต่อไปนี้ แสดงการทำงานของ Client จำนวน 2 โปรแกรม โดยส่งข้อมูลไปยัง Server เดียวกัน
![multiple-client](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-05-client-multiple-client.png)
* โปรแกรมทางฝั่งของ Server ก็จะทำหน้าที่รับข้อมูลที่ส่งมาจาก Client ได้พร้อมกัน
![Server-Multi](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/socket-06-server-receive-data-from-multiple-client.png)

## ติดตั้งโปรแกรม Web Server
สำหรับ Linux นั้นโปรแกรมที่จำลองเว็บเซิร์ฟเวอร์มีหลายตัว เช่น SimpleHTTPServer, BaseHTTPServer, CherryPy และ Flask อ่านเพิ่มเติมได้ที่
* https://wiki.python.org/moin/WebServers
* https://opensource.com/business/16/8/top-5-open-source-web-servers 
* https://ruslanspivak.com/lsbaws-part1/
  
  
* ในกรณีนี้จะยกตัวอย่างการติดตั้ง Apache Web Server Apache ซึ่งเป็น free open source software ที่มีคนนิยมใช้กันมากในปัจจุบัน การติดตั้ง Apache Web Server มีขั้นตอนไม่ยุ่งยาก แสดงดังต่อไปนี้
1. อัพเดทระบบ Linux - Update
```
$ sudo apt-get update
``` 
2. ติดตั้ง Apache - Install
``
$ sudo apt-get install apache2
``


## สร้างเว็บไซต์เพื่อเรียกดูข้อมูลจาก log file

* เพื่อความสะดวกสบาย สามารถเขียนโปรแกรมเพื่อเรียกดูข้อมูลผ่านเว็บบราวเซอร์ 
* แต่ทั้งนี้ที่ฝั่ง Server จะต้องติดตั้งโปรแกรม Web Server เช่น apache ให้เรียบร้อยก่อน และตรวจสอบสถานะการทำงานให้อยู่ในสถานะ `start` เสียก่อน
* ตัวอย่างของโปรแกรม มีดังต่อไปนี้
```
//-----------index.php------------------
<h2> Client Msg: </h2>
<a href="javascript:location.reload(true)">Refresh this page</a>
<br/>
<?php
$filename = "rpi.log";   //กำหนด path ของไฟล์ที่ต้องการจะอ่านให้ถูกต้อง
$file = array_reverse(file($filename));  // แสดงข้อมูลจากบรรทัดล่างสุดก่อน
foreach($file as $line){
    echo $line."<br/>";
}
?>
```
* จากนั้นเปิดเว็บบราวเซอร์ และพิมพ์ url ของ Server ที่ต้องการดูข้อมูล
![Web server](https://github.com/mrolarik/simple-iot/blob/master/img/socket-image/server-web-browser.png)