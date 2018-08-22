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