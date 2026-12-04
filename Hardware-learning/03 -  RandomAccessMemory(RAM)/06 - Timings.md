
## Memory Timings

- Define minimum delays between memory operations.
    
- Expressed in clock cycles rather than nanoseconds.
    
- Affect memory latency and stability.
    

Example: DDR4-3200 16-18-18-36.

## Primary Timings

### CL – CAS Latency

- Delay between the READ command and the availability of the first requested data.
    
- Assumes that the required row is already active.
    
- Does not represent total memory access latency.
    

### tRCD – Row to Column Delay

- Minimum delay between row activation and a column access command.
    
- Allows the activated row to become ready for access.
    

### tRP – Row Precharge Time

- Minimum delay between precharging a bank and activating another row.
    
- Prepares bitlines for the next row activation.
    

### tRAS – Row Active Time

- Minimum time a row must remain active before precharging.
    
- Allows internal DRAM operations and charge restoration to complete.
    

## Row Access Patterns

### Row Hit

- Required row is already active.
    
- Simplified latency: CL.
    

### Row Miss

- No row is currently active in the target bank.
    
- Simplified latency: tRCD + CL.
    

### Row Conflict

- A different row is currently active.
    
- Simplified latency: tRP + tRCD + CL.
    

Actual access latency also depends on additional timing constraints, controller scheduling and transfer overhead.

## Clock Cycles vs. Nanoseconds

CAS latency calculation:

CAS Latency (ns) = (CL × 2000) / Transfer Rate (MT/s)

### Examples

|Memory|CAS Latency|
|---|---|
|DDR4-3200 CL16|10 ns|
|DDR4-3600 CL18|10 ns|
|DDR5-4800 CL40|16.67 ns|
|DDR5-6000 CL30|10 ns|
|DDR5-6400 CL32|10 ns|

- Higher CL does not necessarily mean higher latency in nanoseconds.
    
- Higher transfer rates correspond to shorter I/O clock cycles.
    
- CAS latency is not equivalent to total memory access latency.
    

## Bandwidth vs. Latency

- Bandwidth: amount of data transferred per unit of time.
    
- Latency: time required to complete an operation.
    
- Higher bandwidth does not necessarily reduce latency.
    

## Memory Stability

Factors affecting memory stability:

- Transfer rate.
    
- Memory timings.
    
- Operating voltage.
    
- Temperature.
    
- Integrated Memory Controller.
    
- Motherboard signal integrity.
    

### Unstable Timings

Potential consequences:

- Application crashes.
    
- System freezes.
    
- Boot failures.
    
- Memory errors.
    
- Silent data corruption.
    

## XMP / EXPO

Memory configuration profiles that may specify:

- Transfer rates.
    
- Memory timings.
    
- Operating voltages.
    

Stable operation depends on the entire memory platform.

## Linux Perspective

### Commands

- `sudo dmidecode --type memory`
    
- `sudo decode-dimms`
    

### SPD – Serial Presence Detect

- Stores memory module specifications.
    
- Contains supported timing and operating parameters.
    
- Does not necessarily reflect active memory timings.
    

SPD accessibility depends on hardware and driver support.