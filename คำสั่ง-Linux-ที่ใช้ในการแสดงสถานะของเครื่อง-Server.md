คำสั่ง Linux (Linux Command) ที่ใช้ในการแสดงสถานะของเครื่อง Server แสดงดังต่อไปนี้

## การตรวจสอบสถานะของหน่วยความจำ (Memory)

การตรวจสอบหน่วยความจำบนระบบ Linux สามารถใช้คำสั่ง `free` ตัวอย่างเช่น
```
$ free
              total        used        free      shared  buff/cache   available
Mem:       16402800     4070440     8427736      236216     3904624    11674080
Swap:       6266876           0     6266876
```
ดังนั้น หากต้องการที่จะดูตัวเลือก (option) ของคำสั่ง `free` สามารถทำได้โดยพิมพ์คำสั่ง `free --help` เช่น
```
$ free --help

Usage:
 free [options]

Options:
 -b, --bytes         show output in bytes
 -k, --kilo          show output in kilobytes
 -m, --mega          show output in megabytes
 -g, --giga          show output in gigabytes
     --tera          show output in terabytes
 -h, --human         show human-readable output
     --si            use powers of 1000 not 1024
 -l, --lohi          show detailed low and high memory statistics
 -t, --total         show total for RAM + swap
 -s N, --seconds N   repeat printing every N seconds
 -c N, --count N     repeat printing N times, then exit
 -w, --wide          wide output

     --help     display this help and exit
 -V, --version  output version information and exit

For more details see free(1).
```
เมื่อเปิดดู option ของคำสั่ง `free` จะเห็นว่ามี option ให้เลือกใช้มากมาย แต่ที่น่าสนใจคือ `-h` หรือ `--human` ซึ่งหมายถึงให้แสดงข้อมูลในรูปแบบที่สามารถเข้าใจได้ (human-readable output) สามารถใช้คำสั่งดังต่อไปนี้ `free -h` ผลลัพธ์ที่ได้แสดงดังต่อไปนี้
```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:            15G        3.9G        8.0G        237M        3.7G         11G
Swap:          6.0G          0B        6.0G
```
หากนำผลลัพธ์ที่ได้จากคำสั่งทั้งสองมาเปรียบเทียบ จะเห็นได้ชัดเจนว่า `free -h` แสดงข้อมูลที่เราสามารถเข้าใจได้ง่ายกว่า
```
$ free
              total        used        free      shared  buff/cache   available
Mem:       16402800     4070440     8427736      236216     3904624    11674080

$ free -h
              total        used        free      shared  buff/cache   available
Mem:            15G        3.9G        8.0G        237M        3.7G         11G
```
จากตัวอย่าง จะเห็นว่ามีหน่วยความจำทั้งหมด (total) 15G และหน่วยความจำที่ถูกใช้งาน (used) 3.9G ดังนั้นหากต้องการที่จะใช้คำสั่งเพื่อดึงข้อมูลบางตัวออกมาใช้งาน เช่น ข้อมูลหน่วยความจำทั้งหมด `15G` สามารถทำได้โดย ใช้คำสั่งดังนี้
```
$ free -h | grep 'Mem' | awk '{print $2}'
```
ผลลัพธ์ที่ได้คือ
```
15G
```
แต่หากต้องการแสดงเฉพาะตัวเลข `15` โดยไม่สนใจตัวอักษร (string) `G` ใช้คำสั่งดังต่อไปนี้
```
$ free -h | grep Mem | awk '{print substr($2,1,length($2)-1)}'
```
ผลลัพธ์ที่ได้คือ
```
15
```

### อธิบายคำสั่งที่ใช้งาน

จากตัวอย่างของคำสั่งข้างต้น เห็นได้ว่าคำสั่ง Linux (Linux command line) สามารถที่จะส่งผลลัพธ์ไปคำนวณต่อโดยใช้เครื่องหมาย `|` หรือเรียกว่า `pipe` ดังนั้น เราจึงนำผลลัพธ์ที่ได้จากคำสั่งแรก ส่งไปยังคำสั่งที่สอง และคำสั่งต่อไปเรื่อย ๆ จนได้ผลลัพธ์ที่ต้องการ เช่น

* ผลลัพธ์ที่ได้จากคำสั่งแรก `free -h`
```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:            15G        4.1G        7.8G        233M        3.7G         10G
Swap:          6.0G          0B        6.0G
```
* จากนั้นนำผลลัพธ์ที่ได้ไปทำงานต่อโดยใช้คำสั่ง `grep` ซึ่งคำสั่ง `grep` ใช้สำหรับค้นหา (search) ข้อความ ดังนั้น เมื่อใช้คำสั่ง `grep 'Mem'` จึงหมายถึงค้นหาคำว่า `Mem` จากผลลัพธ์ที่ส่งมาจากคำสั่งแรก ผลลัพธ์ที่ได้ แสดงดังต่อไปนี้
```
$ free -h | grep 'Mem'
Mem:            15G        4.3G        7.7G        233M        3.7G         10G
```
* ขั้นตอนถัดไป หากต้องการแสดงจำนวนของหน่วยความจำ (Memory) ทั้งหมดที่มีอยู่ สามารถส่งผลลัพธ์ที่ได้จากคำสั่ง `grep` ไปประมวลผล โดยใช้คำสั่ง `awk` เข้ามาช่วย ซึ่งคำสั่ง `awk` มาจาก `Aho, Weinberger, Kernighan` ซึ่งเป็นผู้ที่คิดค้นฟังก์ชันการทำงานในการจับคู่ (match) ข้อมูลที่มีรูปแบบ (pattern) ที่ต้องการ 
* ตัวอย่างคำสั่ง `awk` ที่นำมาใช้ในกรณีนี้ แสดงดังต่อไปนี้
```
$ free -h | grep 'Mem' | awk '{print $2}'
15G
```
* จากตัวอย่างคำสั่ง `awk` ข้างต้น คือการสั่งให้แสดง (print) ข้อมูลของคอลัมน์ที่สอง `$2` ผลลัพธ์ที่ได้จึงเป็น `15G` 
* คำสั่ง `awk` ยังสามารถใช้คำสั่งย่อยได้อีก เช่น คำสั่ง `length`, `split` 
* ดังนั้น หากต้องการแสดงเฉพาะตัวเลข `15` จึงสามารถทำได้โดย
```
$ free -h | grep Mem | awk '{print substr($2,1,length($2)-1)}'
15
```
* โดยคำสั่ง `length($2)-1` หมายถึง นับจำนวนของตัวอักษรในคำที่ 2 ($2) ในกรณีนี้นับได้ทั้งสิ้น 3 ตัวอักษร และลบออกไป 1 ตัวอักษร นั่นหมายถึงลบตัวอักษร `G` ดังนั้น ผลลัพธ์ที่ได้คือ `2`
* คำสั่ง `substr($2,1,length($2)-1)` จึงหมายถึงให้เลือกข้อมูลที่จะนำมาแสดง โดยเลือกแสดงตั้งแต่ตัวที่ 1 ถึงตัวที่ 2 
* จากตัวอย่างข้างต้น จึงทำให้ทราบว่าเครื่องคอมพิวเตอร์ที่ใช้งานอยู่มีหน่วยความจำทั้งหมด `15G` ดังนั้น เราสามารถนำตัวเลข `15` ไปใช้ประโยชน์ เช่นส่งข้อมูลไปยัง `NETPIE` เพื่อแสดงผลบน Freeboard 

คำสั่งที่ใช้เพื่อตรวจสอบสถานะของหน่วยความจำ แสดงดังต่อไปนี้

### คำสั่งตรวจสอบหน่วยความจำทั้งหมด
```
$ free -h | grep Mem | awk '{print substr($2,1,length($2)-1)}'
```
### คำสั่งตรวจสอบหน่วยความจำที่ใช้งาน
```
$ free -h | grep Mem | awk '{print substr($3,1,length($3)-1)}'
```

## การตรวจสอบสถานะของ CPU

## การตรวจสอบจำนวนโพรเซส (Running Process)


## การตรวจสอบจำนวนวันที่เปิดเครื่อง (uptime)


รายละเอียดเพิ่มเติม
* https://github.com/Leo-G/DevopsWiki/wiki/How-Linux-CPU-Usage-Time-and-Percentage-is-calculated
* https://docs.python.org/3.4/library/subprocess.html?highlight=subprocess
* https://stackoverflow.com/questions/4514751/pipe-subprocess-standard-output-to-a-variable