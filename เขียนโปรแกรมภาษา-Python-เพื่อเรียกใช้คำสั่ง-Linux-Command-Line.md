```
import subprocess

#usage_cpu = subprocess.call(['./cpu_usage.sh'])
#print("print", subprocess.call(['./cpu_usage.sh']))

usage_cpu = subprocess.Popen('./cpu_usage.sh', shell=True, stdout=subprocess.PIPE)
output = usage_cpu.stdout.read()

print type(output)
```