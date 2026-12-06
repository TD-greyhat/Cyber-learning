
## Physical vs. Usable Memory

- Installed Memory: physically installed RAM.
    
- Usable Memory: physical memory available to the operating system.
    
- Hardware Reserved Memory: memory reserved for hardware or firmware.
    
- Used Memory: memory currently in use.
    
- Available Memory: estimated memory available for new workloads.
    

## Capacity Limitations

Maximum supported memory depends on:

- CPU architecture.
    
- Integrated Memory Controller.
    
- Motherboard.
    
- BIOS/UEFI.
    
- DIMM compatibility.
    
- Operating system limitations.
    

## Addressing

- 32-bit byte addressing provides a theoretical 4 GiB address space.
    
- 64-bit byte addressing provides a theoretical 16 EiB address space.
    
- Actual physical address widths are hardware-dependent.
    
- PAE allows certain 32-bit systems to address more than 4 GiB of physical memory.
    

## Memory Allocation

- Allocation: reserving memory for a workload.
    
- Deallocation: releasing previously allocated memory.
    
- Memory Leak: failure to release memory that is no longer needed.
    
- Memory allocation does not necessarily result in immediate physical memory usage.
    

## Free vs. Available Memory

### Free Memory

- Currently unused physical memory.
    

### Available Memory

- Estimated memory available for new applications without swapping.
    
- Includes certain reclaimable memory regions.
    
- More useful than free memory alone when evaluating Linux memory availability.
    

## Page Cache

- Managed by the operating system kernel.
    
- Caches file data in physical memory.
    
- Reduces storage access.
    
- Improves file access performance.
    
- Can be reclaimed when additional memory is required.
    

## CPU Cache vs. Page Cache

| CPU Cache                  | Page Cache              |
| -------------------------- | ----------------------- |
| Located in CPU             | Located in RAM          |
| Primarily hardware-managed | Kernel-managed          |
| Accelerates memory access  | Accelerates file access |

## Memory Pressure

Occurs when available memory resources become insufficient for workload demands.

Possible kernel responses:

- Memory reclaim.
    
- Cache reclamation.
    
- Swapping.
    
- OOM process termination.
    

## Swap

- Provides additional backing storage for certain memory pages.
    
- Allows inactive memory pages to be moved out of physical RAM.
    
- Storage-based swap is significantly slower than RAM.
    
- Does not provide performance equivalent to additional physical RAM.
    

## Thrashing

Excessive movement of memory pages between RAM and swap.

	Sym ptoms:

- Reduced application responsiveness.
    
- High storage activity.
    
- Frequent swap-in and swap-out operations.
    
- Increased I/O wait.
    
- Potentially high load average.
    

## OOM Killer

Out of Memory Killer.

- Kernel mechanism for handling certain memory exhaustion situations.
    
- Selects and terminates processes to release memory.
    
- Process selection depends on memory usage and OOM scoring.
     
- Events may be recorded in kernel logs.
    

## Memory Bottlenecks

- Capacity: insufficient physical memory.
    
- Bandwidth: insufficient data throughput.
    
- Latency: excessive access delays.
    
- Memory Leak: unreleased memory accumulation.
    
- Thrashing: excessive memory page movement.
    

## Linux Perspective

### Commands

- `free -h`
    
- `cat /proc/meminfo`
    
- `top`
    
- `htop`
    
- `vmstat 1`
    
- `cat /proc/pressure/memory`
    
- `sudo journalctl -k | grep -Ei 'out of memory|oom-kill|killed process'`
    

### Important Metrics

- MemTotal: usable physical memory.
    
- MemFree: unused physical memory.
    
- MemAvailable: estimated available memory.
    
- Cached: cached memory.
    
- Dirty: modified memory awaiting writeback.
    
- SwapTotal: total swap capacity.
    
- SwapFree: unused swap capacity.
    
- si: swap-in activity.
    
- so: swap-out activity.
    
- wa: CPU I/O wait.
    

## PSI – Pressure Stall Information

- Measures resource-related waiting time.
    
- Helps identify memory pressure and performance degradation.
    

## Troubleshooting Principles

- Low free memory does not necessarily indicate memory exhaustion.
    
- Evaluate available memory and memory pressure.
    
- Swap usage alone does not necessarily indicate a problem.
    
- Investigate sustained swap activity.
    
- Monitor process memory usage over time.
    
- Check kernel logs for OOM events.
    
- Additional RAM does not resolve the underlying cause of a memory leak.