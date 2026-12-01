	# RAM – Overview

## Definition

RAM (Random Access Memory) is the primary working memory of a computer.
- Stores active program instructions and data.
- Provides fast access to information required by the CPU.
- Temporarily stores operating system and application data.

## Characteristics

- **Volatile:** Loses its contents without power.
- **Random Access:** Allows direct access to memory addresses.
- **Read/Write:** Supports reading and modifying data.
- **High Speed:** Faster access than secondary storage.
- **Temporary Storage:** Holds active system and application data.

## Memory Hierarchy

From fastest to slowest:
- CPU Registers
- L1 Cache
- L2 Cache
- L3 Cache
- RAM
- SSD
- HDD

Higher levels generally provide:
- Lower latency.
- Lower capacity.
- Higher cost per bit.
## Program Execution

- The operating system creates a process.
- Executable files and libraries are mapped into virtual memory.
- Required memory pages are loaded into RAM as needed.
- The CPU processes instructions and data using caches and registers.
- Memory can be allocated dynamically during execution.
- Memory becomes available for reuse after process termination.

## Memory Performance

### Capacity
- Determines how much data can be stored in physical memory.
- Typically measured in GB.
- Higher capacity does not automatically improve performance.
### Bandwidth
- Amount of data transferred per unit of time.
- Typically measured in GB/s.
### Latency
- Delay between a memory request and its response.
### Transfer Rate
- Number of data transfers per second.
- Typically measured in MT/s.
    
## Memory Shortage

When available memory becomes insufficient:

- Reclaimable cached data may be discarded.
    
- Memory pages may be moved to swap.
    
- System performance may decrease.
    
- The OOM Killer may terminate processes.
    
**Thrashing:** Excessive paging activity that significantly reduces system performance.

## Security Perspective

RAM may contain sensitive information:

- Passwords
    
- Encryption keys
    
- Session tokens
    
- Program instructions
    
- User data
    

Related security concepts:

- Buffer Overflow
    
- Memory Leak
    
- Memory Dump
    
- Rowhammer
    
- Use After Free
    
- ASLR
    
- Memory Isolation
    

## Related Components

- CPU
    
- CPU Cache
    
- Integrated Memory Controller (IMC)
    
- Memory Management Unit (MMU)
    
- Motherboard
    
- Storage Devices
    
- Operating System