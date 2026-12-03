
## SRAM (Static Random Access Memory)

- Typically uses six transistors per memory cell.
    
- Retains data while powered.
    
- Does not require periodic refresh.
    
- Low latency.
    
- Lower storage density.
    
- Higher cost per bit.
    
- Commonly used in CPU caches.
    

## DRAM (Dynamic Random Access Memory)

- Typically uses one transistor and one capacitor per memory cell.
    
- Stores bits using electrical charge.
    
- Requires periodic refresh.
    
- Higher latency than SRAM.
    
- Higher storage density.
    
- Lower cost per bit.
    
- Commonly used as main system memory.
    

## Memory Cell

The basic physical storage unit of memory.

### Capacitor

- Stores electrical charge.
    
- Charge state represents a binary value.
    
- Gradually loses its charge.
    

### Transistor

- Acts as an electronically controlled switch.
    
- Controls access to the capacitor.
    

### Wordline

- Controls the access transistor.
    
- Activates memory cells within a row.
    

### Bitline

- Carries electrical signals during read and write operations.
    

## Rows and Columns

- Memory cells are organized into arrays.
    
- Rows are selected through wordlines.
    
- Columns select data within an activated row.
    

## Sense Amplifier

- Detects small voltage differences.
    
- Amplifies signals representing stored bits.
    
- Restores cell contents after reading.
    

## Row Buffer

- Holds the contents of an activated memory row.
    
- Implemented using sense amplifiers.
    

### Row Hit

- Requested row is already active.
    

### Row Miss

- Requested row must be activated.
    

### Row Conflict

- Another row must be closed before activating the requested row.
    

## Memory Banks

- Partially independent memory units within a DRAM chip.
    
- Contain memory arrays and row buffers.
    
- Allow overlapping memory operations.
    
- Improve memory throughput through Bank-Level Parallelism.
    
- Share certain communication resources.
    

## Physical Memory Hierarchy

- Memory Module (DIMM)
    
- Rank
    
- DRAM Chip
    
- Bank
    
- Row / Column
    
- Memory Cell
    

### Rank

- A logical group of DRAM chips operating together.
    

### Bank

- An internal memory unit within a DRAM chip.
    

## Refresh Cycles

- DRAM capacitors gradually lose electrical charge.
    
- Periodic refresh restores stored data.
    
- Refresh consumes energy and memory resources.
    
- Refresh requirements depend on memory technology and temperature.
    

## Destructive Read

- Reading a DRAM cell disturbs its stored charge.
    
- Sense amplifiers restore the cell contents.
    
- Read restoration and periodic refresh are separate operations.
    

## Integrated Memory Controller (IMC)

- Usually integrated into modern CPUs.
    
- Handles memory read and write requests.
    
- Maps physical addresses to DRAM locations.
    
- Schedules memory operations.
    
- Enforces memory timing requirements.
    
- Schedules refresh commands.
    
- Manages memory channels.
    

## DRAM Commands

- **ACTIVATE:** Opens a memory row.
    
- **READ:** Reads data from an active row.
    
- **WRITE:** Writes data to an active row.
    
- **PRECHARGE:** Closes an active row and prepares the bank for another activation.
    

## MMU vs. IMC

### MMU

- Virtual-to-physical address translation.
    
- Memory access permission checks.
    
- Memory protection.
    

### IMC

- Physical memory communication.
    
- DRAM command scheduling.
    
- Memory channel management.
    

## Security Perspective

### Rowhammer

- Hardware vulnerability associated with DRAM.
    
- Repeated row activation may disturb neighboring memory cells.
    
- Can cause unintended bit flips.
    
- May compromise memory integrity and system security.