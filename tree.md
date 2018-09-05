`tree` เป็นคำสั่งที่ใช้แสดงรายการของไดเร็กทรอรี่ (Directory) และไฟล์ (File) โดยเป็นการแสดงข้อมูลจากไดเร็กทรอรี่ปัจจุบัน

## การติดตั้งโปรแกรม `tree`
* การใช้คำสั่ง `tree` ทำได้โดยพิมพ์คำสั่ง ดังตัวอย่างต่อไปนี้
```
$ tree
```
แต่หากพิมพ์คำสั่งไปแล้วได้รับข้อความกลับมาจากระดับดังต่อไปนี้ แสดงว่ายังไม่ได้ติดตั้งโปรแกรม `tree` จึงไม่สามารถเรียกใช้คำสั่งได้
```
The program 'tree' is currently not installed. You can install it by typing:
sudo apt install tree
```

* การติดตั้งโปรแกรม `tree` สามารถทำได้โดยพิมพ์คำสั่งดังต่อไปนี้
```
$ sudo apt install tree
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  tree
0 upgraded, 1 newly installed, 0 to remove and 2 not upgraded.
Need to get 40.7 kB of archives.
After this operation, 105 kB of additional disk space will be used.
Get:1 http://th.archive.ubuntu.com/ubuntu artful/universe amd64 tree amd64 1.7.0-5 [40.7 kB]
Fetched 40.7 kB in 0s (167 kB/s)
Selecting previously unselected package tree.
(Reading database ... 221222 files and directories currently installed.)
Preparing to unpack .../tree_1.7.0-5_amd64.deb ...
Unpacking tree (1.7.0-5) ...
Setting up tree (1.7.0-5) ...
Processing triggers for man-db (2.7.6.1-2) ...
```

* หากติดตั้งโปรแกรมเสร็จสิ้น สามารถพิมพ์คำสั่ง `tree` เพื่อทดสอบการทำงาน ดังต่อไปนี้
```
$ tree
.
├── core
├── Desktop
│   └── ws
│       └── cpu-usage
│           ├── cpu.sh
│           ├── cpu_usage.sh
│           ├── cpu_usage.sh.save
│           ├── microgear-ZKFCxN5skXCGqsG.cache
│           ├── netpie_cpu_usage.py
│           └── test.py
├── Documents
├── Downloads
│   └── google-chrome-stable_current_amd64.deb
├── examples.desktop
├── jcameron-key.asc
├── Music
├── Pictures
├── Public
├── PycharmProjects
│   └── untitled
│       └── venv
│           ├── bin
│           │   ├── activate
│           │   ├── activate.csh
│           │   ├── activate.fish
│           │   ├── easy_install
│           │   ├── easy_install-3.6
│           │   ├── pip
│           │   ├── pip3
│           │   ├── pip3.6
│           │   ├── python
│           │   ├── python3
│           │   └── python3.6
│           ├── include
│           ├── lib
│           │   └── python3.6
│           │       └── site-packages
│           │           ├── easy-install.pth
│           │           ├── pip-9.0.1-py3.6.egg
│           │           │   ├── EGG-INFO
```
จากตัวอย่างข้างต้น ไดเร็กทรอรี่ปัจจุบันคือ `root directory` จึงทำให้แสดงรายการของไดเร็กทรอรี่และไฟล์ออกมาเป็นจำนวนมาก 

* ตัวอย่างต่อไปนี้แสดงรายการไดเร็กทรอรี่และไฟล์ทั้งหมดจากไดเร็กทรอรี่ `Desktop`
```
kaveepoj@ProLiantMicroServer:~$ cd Desktop/
kaveepoj@ProLiantMicroServer:~/Desktop$ 
kaveepoj@ProLiantMicroServer:~/Desktop$ tree
.
└── ws
    └── cpu-usage
        ├── cpu.sh
        ├── cpu_usage.sh
        ├── cpu_usage.sh.save
        ├── microgear-ZKFCxN5skXCGqsG.cache
        ├── netpie_cpu_usage.py
        └── test.py
```
จากตัวอย่างข้างต้น เข้าไปยังไดเร็กทรอรี่ `Desktop` โดยการพิมพ์คำสั่ง `cd` และตามด้วยชื่อไดเร็กทรอรี่ `Desktop` ก็จะทำให้เข้าไปยังไดเร็กทรอรี่ `Desktop` ได้