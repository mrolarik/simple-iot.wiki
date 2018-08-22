## คำสั่ง Linux (Linux Command) ที่ใช้ในการแสดงสถานะ

### การตรวจสอบสถานะของหน่วยความจำ (Memory)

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


### cpu usage

### running process


### uptime


รายละเอียดเพิ่มเติม
* https://github.com/Leo-G/DevopsWiki/wiki/How-Linux-CPU-Usage-Time-and-Percentage-is-calculated
* https://docs.python.org/3.4/library/subprocess.html?highlight=subprocess
* https://stackoverflow.com/questions/4514751/pipe-subprocess-standard-output-to-a-variable