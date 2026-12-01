
Linux provides several tools to inspect CPU hardware, monitor performance and diagnose problems.

- **CPU Information**
    - `lscpu`: displays CPU architecture, model, cores, threads and cache information.
    - `cat /proc/cpuinfo`: displays detailed CPU information provided by the Linux kernel.
    - `nproc`: shows the number of processing units available to the current process.
        
- **CPU Monitoring**
    - `top`: real-time process and CPU usage monitoring.
    - `htop`: interactive process and CPU monitoring.
    - `uptime`: displays system uptime and Load Average.
    - `mpstat -P ALL 1`: monitors individual CPU usage every second.
        
- **Temperature Monitoring**
    - `sensors`: displays hardware sensor information, including CPU temperatures.
    - `watch -n 1 sensors`: refreshes sensor information every second.
    - `lm-sensors`: package providing hardware sensor monitoring tools.
        
- **Stress Testing**
    - `stress-ng`: generates artificial CPU load for testing.
    - `stress-ng --cpu 4 --timeout 30s`: starts four CPU workers for 30 seconds.
        
- **Useful Packages**
    - `sudo apt install htop`
    - `sudo apt install lm-sensors`
    - `sudo apt install stress-ng`
    - `sudo apt install sysstat`
        
- **Troubleshooting**
    - Use `top` or `htop` to identify resource-intensive processes.
    - Use `sensors` to check CPU temperatures.
    - Use `uptime` to inspect Load Average.
    - Use `mpstat` to identify overloaded CPU cores.
    - Use `stress-ng` to test CPU behavior under load.