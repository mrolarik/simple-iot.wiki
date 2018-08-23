โปรแกรม Etcher เป็นโปรแกรมสำหรับการ Flash หรือ Burn ไฟล์อิมเมจของระบบปฏิบัติการ (OS Image) ลงสู่ SD Card หรือ USB Drive โดยมีให้ดาวน์โหลดทั้งในระบบ MacOS, Linux และ Windows

## การดาวน์โหลดโปรแกรม Etcher

* สามารถเข้าไปดาวน์โหลดได้จากเว็บไซต์ `https://etcher.io` จากนั้นให้คลิกที่ปุ่ม `Download for...` ซึ่งจะมีให้เลือกทั้ง MacOS, Linux และ Windows ในกรณีนี้เลือกดาวน์โหลด `Download for MacOS` เวอร์ชัน 1.4.4 โดยไฟล์มีขนาดเพียง 81.1MB เมื่อคลิกเสร็จเรียบร้อยจากนั้นระบบจะดาวน์โหลดโปรแกรมเก็บไว้ในเครื่องคอมพิวเตอร์ 
![etcher-01](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-01.png)


*  เมื่อคลิกที่ `Download for...` จะปรากฎตัวเลือกสำหรับดาวน์โหลด
![etcher-02](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-02.png)

## การติดตั้งโปรแกรม Etcher

* เมื่อดาวน์โหลดโปรแกรม `Etcher` เสร็จเรียบร้อยให้ดับเบิ้ลคลิกที่ไอคอนของโปรแกรม `Etcher` จากนั้นจะปรากฎหน้าต่างดังตัวอย่างต่อไปนี้ 
![etcher-03](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-03.png)
* จากตัวอย่างหน้าจอข้างต้นให้คลิกและลากรูปของโปรแกรม `Etcher` ทางด้านซ้ายไปวางไว้ในไอคอนรูป `Applications` ด้านขวามือระบบจะทำการคัดลอกไฟล์โปรแกรมไปไว้ใน `Applications` 

*  เมื่อคัดลอกไฟล์ไปไว้ใน `Applications` เป็นที่เรียบร้อยจากนั้นสามารถเปิด `Finder` และเข้าไปที่ `Applications` และค้นหาโปรแกรม `Etcher` หรือคลิกที่รูปแว่นขยาย `Spotlight Search` และพิมพ์ `Etcher` เพื่อค้นหาโปรแกรม จากนั้นระบบจะแสดงรายชื่อของโปรแกรม และให้กดปุ่ม `Enter` เพื่อเรียกใช้โปรแกรม
![etcher-04](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-04.png)

* หน้าจอของโปรแกรม `Etcher` แสดงดังต่อไปนี้
![etcher-05](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-05.png)

## การใช้งานโปรแกรม `Etcher` เพื่อ Flash ระบบปฏิบัติการลง SD Card

* ในขั้นตอนนี้จะต้องดาวน์โหลดระบบปฏิบัติการ Linux ให้พร้อมเสียก่อน โดยอ่านได้จากบทความ [ดาวน์โหลด Ubuntu ที่ใช้ติดตั้งลงใน SD Card](https://github.com/mrolarik/simple-iot/wiki/Ubuntu-builds-for-the-Raspberry-Pi)

* เมื่อโหลดไฟล์ Linux เสร็จเรียบร้อย (โดยในตัวอย่างได้โหลด Linux เวอร์ชัน Ubuntu Mate โดยไฟล์ชื่อ `ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz`) ให้เปิดโปรแกรม `Etcher` และคลิกเลือกที่ปุ่ม `Select Image` จากนั้นจะปรากฎหน้าต่างเพื่อให้เลือกไฟล์อิมเมจที่ต้องการ 
![etcher-05](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-05.png)  

* เมื่อปรากฎหน้าต่างต่อไปนี้ ให้เลือกไฟล์อิมเมจของ Ubuntu Mate คือ `ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz` แล้วคลิกที่ปุ่ม `Open`
![etcher-06](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-06.png)  

* เมื่อกดที่ปุ่ม `Open` จะกลับสู่หน้าจอหลักของโปรแกรม `Etcher` จากนั้นเลือกคลิกที่ปุ่ม `Select Drive` และเลือก Drive ที่เป็น SD Card หาก SD Card ที่นำมามีขนาดไม่เพียงพอระบบจะแสดงข้อความเพื่อแจ้งเตือนเพื่อให้เปลี่ยน SD Card ที่มีขนาดเพียงพอ 
![etcher-07](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-07.png)  

* เมือเปลี่ยน SD Card ที่มีขนาดเพียงพอจะปรากฎดังตัวอย่างต่อไปนี้ ให้คลิกเลือกที่ `SD Card` และกดที่ปุ่ม `Continue`   
![etcher-08](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-08.png)  

* เมื่อกดที่ปุ่ม Continue จากนั้นจะกลับสู่หน้าจอหลักของโปรแกรม ขั้นตอนสุดท้ายคือคลิกที่ปุ่ม `Flash` เพื่อทำการ Flash หรือ Burn ระบบปฏิบัติการ Ubuntu Mate ลงบน SD Card 
![etcher-09](https://github.com/mrolarik/simple-iot/blob/master/img/etcher-image/etcher-09.png)  

* เมื่อทำการ `Flash` เสร็จสิ้น สามารถนำ SD Card ที่ได้ไปเสียบที่เครื่อง Raspberry Pi เพื่อติดตั้งต่อไป