การเขียนโปรแกรมภาษา Python เพื่อเรียกใช้คำสั่ง Linux หรือ Linux Command Line จะต้อง `import` ไลบรารี่ชื่อ `subprocess` ดังนี้

```
import subprocess
```

จากนั้นจึงจะสามารถใช้คำสั่ง เช่น `call` หรือ 'Popen' เพื่อเรียกใช้คำสั่ง Linux ได้ เช่น
```
subprocess.Popen('ls')
```

ผลลัพธ์ที่ได้จากคำสั่ง แสดงดังนี้
```
>>> 17 Jul at 13_13.pdf	MATLAB				 snap
Arduino			Music				 targetDirectory
ArduinoCreateAgent-1.1	opencv-2.4.9			 Templates
Desktop			phonelist.txt			 tensorflow
Documents		Pictures			 Untitled 3.odp
Downloads		Public				 Untitled.ipynb
Dropbox			R				 Videos
examples.desktop	rstudio-server-1.0.44-amd64.deb  VirtualBox VMs
h2oflows		scikit_learn_data		 xdk_web_linux64_3987
keras			seaborn-data
```
ผลลัพธ์ที่ได้คือแสดงรายชื่อไฟล์และโฟลเดอร์ทั้งหมด ซึ่งก็คือคำสั่ง `ls` ใน Linux command


```
import subprocess

#usage_cpu = subprocess.call(['./cpu_usage.sh'])
#print("print", subprocess.call(['./cpu_usage.sh']))

usage_cpu = subprocess.Popen('./cpu_usage.sh', shell=True, stdout=subprocess.PIPE)
output = usage_cpu.stdout.read()

print type(output)
```

```
def used_memory():
        used_mem = subprocess.Popen("free -m | grep Mem | awk '{print $3}'", shell=True, stdout=subprocess.PIPE)
        used_mem = int(used_mem.stdout.read())/1024

        return used_mem


def running_process():
        run_process = subprocess.Popen("ps aux | wc -l", shell=True, stdout=subprocess.PIPE)
        run_process = run_process.stdout.read()

        return run_process

        total_mem = total_memory()
        used_mem = used_memory()

        run_process = running_process()
```


### รายละเอียดเพิ่มเติม
https://docs.python.org/3.4/library/subprocess.html?highlight=subprocess