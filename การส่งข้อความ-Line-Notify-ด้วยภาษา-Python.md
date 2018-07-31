สำหรับการเขียนโปรแกรมภาษา Python เพื่อส่งข้อความแจ้งเตือน (Notify) ผ่านโปรแกรม LINE นั้นจะต้องใช้ไลบรารี่ของ `requests` เข้ามาช่วยในการส่ง โดยไลบรารี่ `requests` ติดตั้งมาพร้อมกับ Python แต่หากไม่สามารถ `import` มาใช้งานได้ สามารถติดตั้งได้ด้วยคำสั่ง
```
$ sudo pip install requests
```  
จากนั้นให้เข้าไปที่เว็บไซต์ https://notify-bot.line.me เพื่อเข้าไปขอ `token`

อ่านรายละเอียดเพิ่มเติม [การส่งข้อมูลระหว่าง client และ server ผ่าน socket](https://github.com/mrolarik/simple-iot/wiki/การส่งข้อมูลระหว่าง-client-และ-server-ผ่าน-socket)


บทความต้นฉบับ https://jackrobotics.me/line-notify-ด้วย-python-fbab52d1549