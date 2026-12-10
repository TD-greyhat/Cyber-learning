
## Linux Memory Accounting

- Total: Total usable physical memory.
    
- Free: Currently unused memory.
    
- Available: Estimated memory available without swapping.
    
- Buff/cache: Memory used for buffers and caches.
    
- Low free memory does not necessarily indicate memory pressure.
    

```
free -h
```

## Page Cache

- Kernel-managed cache of file contents.
    
- Reduces unnecessary storage access.
    
- Clean file-backed pages can be reclaimed.
    
- Dirty file-backed pages may require writeback.
    

### Writeback

- Writes modified file-backed data to storage.
    
- Application write completion does not necessarily guarantee persistent storage.
    

## /proc Filesystem

Virtual filesystem exposing kernel and process information.

Important files:

- `/proc/meminfo`
    
- `/proc/vmstat`
    
- `/proc/PID/status`
    
- `/proc/PID/maps`
    
- `/proc/PID/smaps`
    
- `/proc/PID/smaps_rollup`
    

### Current Shell PID

```
echo $$
```

### Process Status

```
cat /proc/$$/status
```

## Memory Information

```
cat /proc/meminfo
```

Important fields:

- MemTotal
    
- MemFree
    
- MemAvailable
    
- Cached
    
- Buffers
    
- AnonPages
    
- Dirty
    
- Writeback
    
- SwapTotal
    
- SwapFree
    
- Slab
    
- SReclaimable
    
- SUnreclaim
    

## Process Memory Monitoring

```
top
```

Sort processes by memory usage using `M`.

```
ps aux --sort=-rss | head -n 10
```

### Process Memory Statistics

```
grep -E 'VmSize|VmRSS|VmSwap|Threads' /proc/$$/status
```

- VmSize: Virtual memory size.
    
- VmRSS: Resident memory size.
    
- VmSwap: Accounted swapped-out anonymous memory.
    
- Threads: Number of threads.
    

Increasing RSS alone does not prove a memory leak.

## Kernel Memory

The kernel requires memory for internal data structures.

Examples:

- Process management.
    
- Filesystem structures.
    
- Networking.
    
- Memory management.
    

### Slab Allocator

- Efficient allocation and reuse of kernel objects.
    
- Manages smaller objects within larger memory allocations.
    

```
sudo slabtop
```

## Memory Reclamation

The kernel may reclaim memory through:

- Dropping clean file-backed pages.
    
- Writing back dirty file-backed pages.
    
- Swapping eligible anonymous pages.
    
- Reclaiming eligible kernel caches.
    

### kswapd

Kernel thread involved in background memory reclamation.

```
ps -e | grep kswapd
```

## Memory Pressure

Occurs when memory demands become difficult to satisfy.

### PSI – Pressure Stall Information

Measures time lost due to resource pressure.

```
cat /proc/pressure/memory
```

- some: At least one task is stalled.
    
- full: All non-idle tasks are simultaneously stalled.
    
- avg10: Average pressure over 10 seconds.
    
- avg60: Average pressure over 60 seconds.
    
- avg300: Average pressure over 300 seconds.
    
- total: Cumulative stall time in microseconds.
    

## Control Groups – cgroups

Linux kernel mechanism for resource accounting and control.

Common resources:

- Memory.
    
- CPU.
    
- I/O.
    

A process group may experience memory exhaustion despite sufficient system-wide available memory.

### cgroups v2

```
cat /proc/self/cgroup
```

```
ls /sys/fs/cgroup/
```

Important memory controller files:

- memory.current: Current memory usage.
    
- memory.max: Hard memory limit.
    
- memory.high: Reclaim and throttling threshold.
    
- memory.events: Memory-related events.
    
- memory.stat: Detailed memory statistics.
    

## OOM Killer

OOM – Out of Memory.

- May terminate processes when memory demands cannot be satisfied.
    
- Victim selection depends on memory usage and OOM scoring.
    
- Does not necessarily select the largest process.
    

### OOM Logs

```
sudo journalctl -k | grep -Ei 'out of memory|oom-kill|killed process'
```

### OOM Score

```
cat /proc/$$/oom_score
```

### OOM Score Adjustment

```
cat /proc/$$/oom_score_adj
```

### Global OOM vs. cgroup OOM

- Global OOM: System-wide memory allocation problem.
    
- cgroup OOM: Memory exhaustion within a constrained process group.
    

## Diagnostic Workflow

1. Check available memory using `free -h`.
    
2. Examine swap and I/O activity using `vmstat 1`.
    
3. Check memory pressure using PSI.
    
4. Identify high-memory processes using `top` or `ps`.
    
5. Examine individual process memory statistics.
    
6. Investigate kernel logs for OOM events.
    
7. Check cgroup memory limits when applicable.
    

## Important Distinctions

- Low free memory does not necessarily indicate memory exhaustion.
    
- Swap usage does not necessarily indicate active swapping.
    
- High virtual memory usage does not equal high physical memory usage.
    
- Increasing RSS does not prove a memory leak.
    
- Kernel memory is not entirely attributable to user-space processes.
    
- System-wide available memory does not guarantee that a constrained application can allocate additional memory.