
## Process Memory Layout

A process virtual address space contains multiple memory regions with different purposes and access permissions.

|Region|Purpose|Typical Permissions|
|---|---|---|
|Text|Machine instructions|r-x|
|Read-only Data|Constant data|r--|
|Data|Initialized static-duration variables|rw-|
|BSS|Zero-initialized static-duration variables|rw-|
|Heap|Dynamic memory allocation|rw-|
|Stack|Function calls and local data|rw-|
|Memory Mappings|Files, libraries and other mappings|Variable|

Virtual memory layout does not represent physical RAM placement.

## Text Segment

- Contains executable machine instructions.
    
- Typically readable and executable.
    
- Normally not writable.
    
- Clean executable pages may be shared between processes.
    

## Read-only Data

- Commonly associated with the `.rodata` section.
    
- Contains string literals and certain constant data.
    
- Typically readable but not writable or executable.
    
- Exact placement depends on compiler and linker decisions.
    

## Data Segment

- Commonly associated with the `.data` section.
    
- Contains non-zero-initialized static-duration variables.
    
- Variables exist throughout the program lifetime.
    
- Typically readable and writable.
    

Example:

```
int global_value = 42;
```

## BSS Segment

BSS – Block Started by Symbol.

- Contains zero-initialized static-duration variables.
    
- Does not require storing all zero bytes in the executable file.
    
- Physical pages may be allocated through demand paging.
    

Example:

```
int global_counter;
static int error_count = 0;
```

## Heap

Memory used for dynamic allocation.

- Supports runtime memory allocation.
    
- Allocated objects may outlive the function that created them.
    
- Managed by memory allocators and language runtimes.
    
- Additional virtual memory may be requested from the kernel.
    

### C Memory Allocation

- `malloc()`: Allocates memory.
    
- `calloc()`: Allocates and zero-initializes memory.
    
- `realloc()`: Resizes an allocation.
    
- `free()`: Releases allocated memory.
    

### Memory Allocator

- Manages allocated and free memory blocks.
    
- May reuse previously acquired memory.
    
- Does not require a system call for every allocation.
    
- May obtain additional memory through `brk()` or `mmap()`.
    

## Garbage Collection

- Automatically reclaims eligible unreachable objects.
    
- Used by managed language runtimes.
    
- Does not prevent all memory leaks.
    
- Unnecessary reachable objects may continue consuming memory.
    
- Reclaimed runtime memory is not necessarily returned immediately to the OS.
    

## Stack

Memory region commonly used for:

- Function calls.
    
- Local variables.
    
- Return addresses.
    
- Saved registers.
    
- Temporary data.
    

### LIFO

Last In, First Out.

- Push: Adds an element.
    
- Pop: Removes the most recently added element.
    

### Stack Pointer

- CPU register identifying the current stack position.
    
- RSP on x86-64.
    
- Stack commonly grows toward lower addresses on x86-64.
    

## Stack Frames

Memory associated with individual function calls.

May contain:

- Local variables.
    
- Return address.
    
- Saved registers.
    
- Function arguments.
    
- Temporary data.
    

Exact layout depends on architecture, calling convention and compiler optimization.

## Function Calls

### CALL

On x86-64, a conventional CALL instruction:

- Saves the return address on the stack.
    
- Transfers execution to the called function.
    

### RET

- Retrieves the return address.
    
- Returns execution to the caller.
    

### Related Registers

- RIP: Instruction Pointer.
    
- RSP: Stack Pointer.
    
- RBP: Optional frame/base pointer.
    

## Stack Overflow

Occurs when stack usage exceeds available stack space.

Common causes:

- Excessive recursion.
    
- Excessively large stack allocations.
    

Stack overflow is not equivalent to stack buffer overflow.

## Stack vs. Heap

|Stack|Heap|
|---|---|
|Function-related storage|Dynamic allocation|
|Commonly automatic lifetime|Explicit release or runtime management|
|Often inexpensive allocation|Allocator-managed allocation|
|Normally separate per thread|Shared within a process|
|Limited stack space|More flexible allocation|

Both use the same underlying physical memory system.

## Thread Memory Layout

Threads within a process normally share:

- Virtual address space.
    
- Executable code.
    
- Global data.
    
- Heap.
    
- Memory mappings.
    

Each thread normally has its own:

- Stack.
    
- Register state.
    
- Execution context.
    

Separate thread stacks do not provide process-level memory isolation.

## Memory Mapping – mmap()

Maps memory regions into a process virtual address space.

Common uses:

- File-backed mappings.
    
- Anonymous memory.
    
- Shared libraries.
    
- Shared memory.
    
- Dynamic memory allocation.
    

### MAP_SHARED

- Modifications can be visible through other shared mappings.
    
- File-backed modifications may be written back to the file.
    

### MAP_PRIVATE

- Modifications remain private.
    
- Uses Copy-on-Write when required.
    
- Private modifications do not update the original file.
    

## ASLR

Address Space Layout Randomization.

- Randomizes locations of selected virtual memory regions.
    
- Reduces predictability of memory addresses.
    
- Helps mitigate certain memory corruption attacks.
    
- Does not eliminate underlying vulnerabilities.
    

### PIE

Position Independent Executable.

- Supports loading executable code at different virtual addresses.
    

## Security Perspective

Common memory-related vulnerabilities:

- Stack Buffer Overflow.
    
- Heap Buffer Overflow.
    
- Use-After-Free.
    
- Double Free.
    
- Memory Leak.
    
- Invalid Pointer Dereference.
    
- Race Condition.
    
- Control Flow Corruption.
    

Defense mechanisms:

- ASLR.
    
- NX.
    
- Stack Canaries.
    
- Guard Pages.
    
- Page Permissions.
    
- PIE.
    

## Linux Commands

### Process Memory Map

```
cat /proc/$$/maps
```

### Program Section Sizes

```
size /bin/bash
```

### ELF Sections

```
readelf -S /bin/bash
```

### ELF Program Headers

```
readelf -l /bin/bash
```

### Detailed Memory Map

```
pmap -x $$
```

### Stack Soft Limit

```
ulimit -s
```

### ASLR Configuration

```
cat /proc/sys/kernel/randomize_va_space
```

### Observe ASLR

```
bash -c 'cat /proc/$$/maps | grep -E "\[heap\]|\[stack\]"'
```

## Important Distinctions

- Virtual memory layout is not physical memory layout.
    
- Stack allocation speed is not physical RAM access speed.
    
- Stack overflow and stack buffer overflow are different problems.
    
- ELF sections are not identical to runtime memory mappings.
    
- Memory allocation does not necessarily allocate physical RAM immediately.
    
- Garbage collection does not prevent all memory leaks.
    
- Threads share an address space but normally have separate stacks.