ตัวอย่างจำลอง **การส่งข้อมูลระหว่าง client และ server ผ่าน socket** สามารถทำได้โดย

## โปรแกรมฝั่ง Server
* เริ่มต้นที่สร้างไฟล์ภาษา Python ชื่อ **server.py** ไว้ในโฟลเดอร์ที่ต้องการ
* โปรแกรมการทำงานในฝั่งของ Server มีดังต่อไปนี้
```
#-----------server.py-------------
import socket
import io

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
host = ''    # ip server
port = 1234  # define any number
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