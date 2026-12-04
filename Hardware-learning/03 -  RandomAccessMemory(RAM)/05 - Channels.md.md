
## Memory Bus

Communication interface between the memory controller and system memory.

### Data Bus

- Transfers actual memory data.
    

### Address Bus

- Specifies the requested memory location.
    

### Command / Control Bus

- Controls memory operations.
    
- Carries memory commands and control signals.
    

## Memory Channel

- Independently controlled communication interface.
    
- Connects the memory controller to system memory.
    
- A conventional DDR4 channel has a 64-bit data bus.
    

## Channel Configurations

### Single Channel

- One active memory channel.
    
- 64-bit aggregate data width in conventional DDR4 systems.
    

### Dual Channel

- Two independent memory channels.
    
- 128-bit aggregate data width.
    
- Increased theoretical memory bandwidth.
    

### Quad Channel

- Four independent memory channels.
    
- 256-bit aggregate data width.
    
- Common in workstations and servers.
    

## Theoretical Bandwidth

DDR4-3200 example:

|Configuration|Bandwidth|
|---|---|
|Single Channel|25.6 GB/s|
|Dual Channel|51.2 GB/s|
|Quad Channel|102.4 GB/s|
|Octa Channel|204.8 GB/s|

Actual performance depends on workload and memory efficiency.

## Memory Slots

- DIMM slot count does not determine channel count.
    
- Multiple DIMM slots may belong to the same channel.
    
- Four installed modules do not necessarily provide Quad Channel.
    
- Correct module placement depends on motherboard specifications.
    

## Channel vs. Rank vs. Bank

### Channel

- Communication interface between the memory controller and memory.
    

### Rank

- Group of DRAM chips operating together.
    
- Provides the required channel or subchannel data width.
    
- Multiple ranks may share the same channel.
    
- Dual Rank does not mean Dual Channel.
    

### Bank

- Partially independent memory unit inside a DRAM chip.
    
- Contains memory arrays and row buffers.
    

## Memory Hierarchy

- Integrated Memory Controller
    
- Channel
    
- DIMM
    
- Rank
    
- DRAM Chip
    
- Bank
    
- Row / Column
    
- Memory Cell
    

## Memory Interleaving

Distributes memory addresses across different memory resources.

### Channel Interleaving

- Distributes memory accesses across channels.
    

### Rank Interleaving

- Distributes memory accesses across ranks.
    

### Bank Interleaving

- Distributes memory accesses across banks.
    

### Benefits

- Improved memory parallelism.
    
- Overlapping memory operations.
    
- Improved memory throughput.
    
- Better resource utilization.
    

## Asymmetric Channel Configuration

- Uses memory channels with different capacities.
    
- Matching memory regions may operate in interleaved mode.
    
- Remaining memory may operate in Single Channel mode.
    
- Depends on memory controller and platform support.
    

## DDR5 Subchannels

- Two independent 32-bit subchannels per conventional DIMM.
    
- 64-bit aggregate data width.
    
- Improved memory scheduling and parallelism.
    
- More efficient resource utilization.
    
- Not equivalent to two independent 64-bit memory channels.
    

## Performance

Additional memory channels primarily increase available bandwidth.

Bandwidth-sensitive workloads:

- Integrated graphics.
    
- Large dataset processing.
    
- Scientific computing.
    
- Certain virtualization workloads.
    

Higher bandwidth does not guarantee proportional application performance improvements.

## Linux Perspective

### Commands

- `sudo dmidecode --type memory`
    
- `sudo lshw -class memory`
    

### Relevant Information

- Module capacity.
    
- Memory generation.
    
- Configured memory speed.
    
- Slot location.
    
- Rank count.
    
- Data width.
    

Active channel information may not be reliably available through firmware-reported data.