**tmux** เป็นโปรแกรมที่อนุญาตให้ผู้ใช้งานสามารถที่จะเข้าถึง terminal ให้หลาย session โดยอยู่ภายใน terminal เดียว ซึ่งจะเป็นประโยชน์อย่างมากเมื่อต้องสั่งให้หลาย ๆ โปรแกรมทำงานพร้อมกัน จะได้หลีกเลี่ยงการเปิดหลาย ๆ terminal ให้เต็มหน้าจอ  
   
![tmux](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/Tmux_logo.svg/608px-Tmux_logo.svg.png)

## การติดตั้งโปรแกรม tmux
* ให้เปิด terminal และพิมพ์คำสั่ง tmux ดังตัวอย่างต่อไปนี้
```
$ tmux 
The program 'tmux' is currently not installed. You can install it by typing:
sudo apt install tmux
```
* จากตัวอย่างหากยังไม่ได้ติดตั้งโปรแกรม tmux จะขึ้นข้อความเตือน และบอกวิธีการติดตั้งโปรแกรมให้ ดังนั้นให้พิมพ์คำสั่ง ดังต่อไปนี้เพื่อติดตั้งโปรแกรม tmux

```
sudo apt install tmux
```

* ss

```
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  tmux
0 upgraded, 1 newly installed, 0 to remove and 173 not upgraded.
Need to get 223 kB of archives.
After this operation, 601 kB of additional disk space will be used.
Get:1 http://th.archive.ubuntu.com/ubuntu xenial/main amd64 tmux amd64 2.1-3build1 [223 kB]
Fetched 223 kB in 0s (684 kB/s)
Selecting previously unselected package tmux.
(Reading database ... 614642 files and directories currently installed.)
Preparing to unpack .../tmux_2.1-3build1_amd64.deb ...
Unpacking tmux (2.1-3build1) ...
Processing triggers for man-db (2.7.5-1) ...
Setting up tmux (2.1-3build1) ...
```