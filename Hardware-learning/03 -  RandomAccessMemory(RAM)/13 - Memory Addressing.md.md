
## Memory Address

- Numerical identifier of a location within an address space.
    
- Address identifies the location of data.
    
- Value represents the data stored at that location.
    

## Byte Addressing

- Each address identifies one byte of memory.
    
- Multi-byte values occupy multiple consecutive addresses.
    
- CPU instructions determine the size of the accessed data.
    
- Byte addressing does not determine physical memory transfer size.
    

## Hexadecimal Addressing

- Base-16 number system.
    
- Uses digits 0–9 and A–F.
    
- One hexadecimal digit represents four bits.
    
- Two hexadecimal digits represent eight bits.
    
- The `0x` prefix indicates hexadecimal notation.
    

Example:

- Binary: `11111111`
    
- Hexadecimal: `0xFF`
    
- Decimal: `255`
    

## Address Space

The set of possible addresses within an addressing system.

Address count = 2^n

Where n represents the address width in bits.

|Address Width|Byte-addressable Space|
|---|---|
|8-bit|256 B|
|16-bit|64 KiB|
|32-bit|4 GiB|
|40-bit|1 TiB|
|48-bit|256 TiB|
|64-bit|16 EiB|

- Address space is not equivalent to installed physical memory.
    
- Actual physical and virtual address widths are architecture-dependent.
    

## Physical Address

- Address within the physical address space.
    
- May identify RAM or memory-mapped hardware resources.
    
- RAM addresses are mapped to DRAM locations by the memory controller.
    

### Physical Address Mapping

The IMC maps RAM addresses to:

- Channel.
    
- Rank.
    
- Bank.
    
- Row.
    
- Column.
    

## Virtual Address

- Address used by a process within its virtual address space.
    
- Translated into a physical address by the MMU.
    
- Different processes can use identical virtual addresses mapped to different physical locations.
    
- Virtual memory regions can also share physical memory through controlled mappings.
    

### Advantages

- Process isolation.
    
- Memory protection.
    
- Flexible memory allocation.
    
- Controlled memory sharing.
    
- Paging and swapping.
    

## MMU – Memory Management Unit

Hardware responsible for:

- Virtual-to-physical address translation.
    
- Memory access permission checks.
    

### Page Tables

- Managed by the operating system.
    
- Describe virtual-to-physical memory mappings.
    
- Contain access permission information.
    
- Used by the MMU during address translation.
    

## MMU vs. IMC

|MMU|IMC|
|---|---|
|Virtual-to-physical translation|Physical-to-DRAM mapping|
|Memory protection|DRAM communication|
|Uses page tables|Controls memory channels|
|Checks access permissions|Manages DRAM timings and refresh|

## Pointers

- Variables that store memory addresses.
    
- Allow indirect access to objects and memory locations.
    

### C Example

```
int number = 42;
int *ptr = &number;
```

- `&number`: address of the variable.
    
- `ptr`: pointer containing the address.
    
- `*ptr`: dereferenced value.
    

### Pointer-related Errors

- Null pointer dereference.
    
- Dangling pointer.
    
- Use-after-free.
    
- Buffer overflow.
    
- Invalid memory access.
    

## Memory Alignment

- Placement of data at suitable address boundaries.
    
- Natural alignment commonly matches the data type size.
    
- Unaligned accesses may require additional hardware operations.
    
- Alignment requirements depend on the architecture and instruction.
    

## MMIO – Memory-Mapped I/O

- Maps hardware device resources into the physical address space.
    
- Allows CPU memory operations to access device registers.
    
- Commonly used by device drivers.
    
- MMIO addresses do not necessarily correspond to physical RAM.
    

Examples:

- GPU.
    
- Network controller.
    
- USB controller.
    
- Storage controller.
    

## Memory Protection

- MMU checks memory access permissions.
    
- Invalid or unauthorized accesses may generate CPU exceptions.
    
- The operating system handles these exceptions.
    
- Linux may deliver SIGSEGV for invalid memory accesses.
    
- Not every page fault represents an application error.
    

## Process Isolation

- Processes have separate virtual address spaces.
    
- Access to other processes' memory is restricted.
    
- Protects application data and system integrity.
    
- Controlled shared memory mappings are possible.
    

## Linux Perspective

### Address Width

```
lscpu | grep -i 'address sizes'
```

### Virtual Memory Maps

```
cat /proc/self/maps
cat /proc/$$/maps
```

### Physical Address Map

```
sudo cat /proc/iomem
```

### Memory Mapping Permissions

- `r`: Read.
    
- `w`: Write.
    
- `x`: Execute.
    
- `p`: Private mapping.
    
- `s`: Shared mapping.
    
- `-`: Permission absent.
    

## Memory Access Overview

- CPU instruction generates a virtual memory access.
    
- MMU translates the virtual address and checks permissions.
    
- CPU cache may satisfy the memory request.
    
- On a DRAM access, the IMC maps the physical address to the appropriate memory location.
    
- DRAM operations retrieve or modify the requested data.