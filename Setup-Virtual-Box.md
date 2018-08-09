* ก่อนที่จะติดตั้ง Linux ลงไปในโปรแกรม `Virtual Box` บนเครื่อง `Mac` จะต้องตรวจสอบระบบของ Mac ก่อน โดยคลิกที่ไอคอน (Icon) `Mac`  และเลือก `About This Mac`  
![about this Mac](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-01.png)   
* จะปรากฎหน้าต่าง ดังรูปต่อไปนี้    
![macOS](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-02.png) 
* จากหน้าจอข้างต้นให้ตรวจสอบจำนวน `memory` ขนาดของดิส (Disk) ของเครื่อง Mac 
* ต่อไปกำหนด `Name and operating system` โดยเลือก `Type` และ `Version` ของ Linux ให้ถูกต้อง ส่วน `Name` สามารถกำหนดชื่อเองได้  
![name operating system](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-03.png)
* กำหนด `Memory size` ในการกำหนดขนาดนั้นจะต้องไม่ให้เยอะจนเกินไป เพราะจะทำให้เครืื่อง Mac ทำงานช้า แต่หากกำหนดน้อยเกินไป virtual machine ก็จะทำงานช้า เช่นกัน
![memory](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-04.png) 
* เลือก `Hard disk` โดยให้เลือก `Create a virtual hard disk now` และคลิกที่ปุ่ม `create`  
![macOS](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-05.png) 
* เลือก `Hard disk file type` โดยเลือกที่ `VDI (VirtualBox Disk Image) จากนั้นกดที่ปุ่ม `continue`     
![VDI](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-06.png)  
* เลือก `Storage on physical hard disk` โดยเลือกแบบ `Dynamically allocated` จากนั้นกดที่ปุ่ม `continue`  
![storage](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-07.png)  
* เลือก `File location and size` โดยขั้นต่ำที่โปรแกรมจะกำหนดให้คือ 10GB แต่ให้กำหนดเป็น `30GB` ขึ้นไป เพื่อการ update และใช้งานในอนาคต
![30ฌฺ](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-08.png)  
* เมื่อกำหนดค่าเบื้องต้นเสร็จเรียบร้อย จากนั้นให้คลิกที่ปุ่ม `Settings` เพื่อกำหนดค่าต่าง ๆ เพิ่มเติม    
![setting](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-09.png)  
* เลือกที่ tab `General` เพื่อตรวจ `Name` และ `Type` ให้ถูกต้อง  
![general](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-10.png)  
* เลือกที่ tab `System` และเลือกที่ `Processor` สามารถกำหนดจำนวนของ `CPU` ได้  
![cpu](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-11.png)  
* เลือกที่ tab `storage` ตรง `Controller: IDE` เลือกที่รูปดิสตรงข้อความ `Empty`
![VDI](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-12.png)  
* จากนั้นที่ `Optical Drive` ให้กดที่รูป `Disk` และเลือกที่ `Choose Virtual Optical Disk File...`  
![disk](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-13.png)  
* เลือกไฟล์ `.iso` ซึ่งเป็นไฟล์ของ `ubuntu` ที่ได้ดาวน์โหลดมาในตอนแรก  
![iso](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-14.png)  
![ubuntu iso](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-15.png)  
* จากนั้นตรง `Controller: IDE` ก็จะปรากฎชื่อไฟล์ `.iso` 
![ubuntu iso](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-16.png) 
* จากนั้นให้เลือกที่ tab `Network` และเปลี่ยนจาก `NAT` เป็น `Bridged Adapter` และคลิกที่ปุ่ม `ok`  
![Network](https://github.com/mrolarik/simple-iot/blob/master/img/virtual-box-img/virtual-box-setup/virtual-box-setup-17.png)