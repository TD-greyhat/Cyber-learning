### RAM – Virtual Memory

## Virtual Memory

Memory management abstraction providing processes with virtual address spaces.

Main purposes:

- Process isolation.
- Memory protection.
- Flexible memory allocation.
- Efficient physical memory usage.
- Controlled memory sharing.
- Abstraction of physical memory locations.

Virtual memory is not equivalent to swap.

## Pages and Page Frames

### Page

- Fixed-size unit of virtual memory.

### Page Frame

- Corresponding fixed-size unit of physical memory.

Common x86-64 page sizes:

- 4 KiB.
- 2 MiB.
- 1 GiB.

Contiguous virtual pages do not require contiguous physical frames.

## Virtual Address Structure

A virtual address consists of:

- Virtual Page Number (VPN).
- Page Offset.

For 4 KiB pages:

- Page offset occupies 12 bits.
- Address translation replaces the virtual page number with a physical frame number.
- Page offset remains unchanged.

Example:

- Virtual address: `0x1234`
- Virtual page: `0x1`
- Page offset: `0x234`
- Physical frame: `0x8`
- Physical address: `0x8234`

## Page Tables

- Managed by the operating system.
- Stored in physical memory.
- Describe virtual-to-physical mappings.
- Contain memory access permissions.
- Used by the MMU.

### PTE – Page Table Entry

Common fields and flags:

- Physical Frame Number.
- Present Bit.
- Read/Write Bit.
- User/Supervisor Bit.
- NX Bit.
- Accessed Bit.
- Dirty Bit.

### Multi-Level Page Tables

- Hierarchical page table structure.
- Reduces memory overhead for sparse address spaces.
- Page Walk retrieves address translation information.

## TLB – Translation Lookaside Buffer

CPU cache for address translations and associated access information.

### TLB Hit

- Required translation is cached.

### TLB Miss

- Required translation is not cached.
- May require a page walk.

A TLB miss does not necessarily cause a page fault.

### TLB vs. CPU Cache

- TLB caches address translations.
- CPU cache stores data and instructions.

## Page Fault

CPU exception generated when a memory access cannot be completed using the current page mappings or permissions.

Possible causes:

- Missing physical mapping.
- Swapped-out page.
- Demand paging.
- Copy-on-Write.
- Invalid memory access.
- Permission violation.

### Page Fault Handling

- CPU generates an exception.
- Kernel examines the memory access.
- Kernel resolves valid faults when possible.
- Page tables are updated if necessary.
- Instruction may be retried.
- Invalid accesses may result in SIGSEGV.

### Minor Page Fault

- Does not require storage I/O to resolve.

### Major Page Fault

- Requires storage I/O to resolve.

Not every page fault represents an application error.

## Demand Paging

- Physical pages are provided when required.
- Applications do not necessarily load all executable content at startup.
- Virtual memory allocation does not necessarily allocate physical RAM immediately.

Advantages:

- Reduced physical memory usage.
- Reduced unnecessary loading.
- Efficient memory allocation.

## Anonymous Memory

Memory without ordinary file backing.

Examples:

- Heap.
- Stack.
- Dynamically allocated objects.

Modified anonymous pages may require swap backing before reclamation.

## File-backed Memory

Memory associated with file contents.

Examples:

- Executables.
- Shared libraries.
- Memory-mapped files.

Clean file-backed pages can be reclaimed and loaded again from the original file.

Modified shared mappings may require writeback.

Private modifications may create anonymous pages through Copy-on-Write.

## Swap

- Provides backing storage for certain memory pages.
- Allows physical frames to be reclaimed.
- Swapped-out pages can be restored when accessed.
- Virtual addresses remain unchanged even when physical locations change.

### Swap In

- Retrieve a swapped-out page.

### Swap Out

- Move eligible page contents to swap backing.

## Copy-on-Write (COW)

Allows multiple mappings to share physical pages until a private modification is required.

Common use case:

- Linux `fork()`.

Process:

- Share physical pages.
- Write-protect eligible mappings.
- Write attempt generates a page fault.
- Kernel creates a private copy when necessary.
- Update the writing process's mapping.
- Retry the instruction.

Advantages:

- Reduced memory consumption.
- Reduced unnecessary copying.
- Preserved process isolation.

## Memory Overcommit

Allows memory commitments to exceed available physical backing under certain policies.

Potential consequences:

- Allocation failures.
- Memory pressure.
- OOM Killer events.

### Linux Overcommit Modes

- `0`: Heuristic overcommit.
- `1`: Permissive overcommit.
- `2`: Commit-limit-based checking.

### Memory Commit Statistics

- CommitLimit: Calculated memory commitment limit.
- Committed_AS: Accounted memory commitments.

Committed memory is not equivalent to resident physical memory.

## Process Memory Statistics

### VIRT

- Total virtual memory mapping size.
- Not equivalent to physical RAM usage.

### RES / RSS

- Resident memory currently present in physical RAM.

### SHR

- Shared or potentially shareable resident memory.

### PSS

- Proportional Set Size.
- Distributes shared physical page costs proportionally across mappings.

## Security Perspective

Virtual memory supports:

- Process isolation.
- Page permissions.
- NX protection.
- ASLR.
- Guard pages.
- User/supervisor protection.
- Controlled memory sharing.

### Guard Pages

- Inaccessible memory pages.
- Can help detect certain memory boundary violations.

## Linux Commands

### Page Size

```bash
getconf PAGESIZE
```

### Virtual Memory Statistics

```bash
vmstat 1
```

### System Page Fault Statistics

```bash
grep -E '^pgfault |^pgmajfault ' /proc/vmstat
```

### Process Page Fault Statistics

```bash
ps -o pid,comm,min_flt,maj_flt -p $$
```

### Process Memory Usage

```bash
grep -E 'VmSize|VmRSS|VmSwap' /proc/$$/status
```

### Detailed Memory Statistics

```bash
cat /proc/$$/smaps_rollup
```

### Swap Information

```bash
swapon --show
```

### Overcommit Configuration

```bash
cat /proc/sys/vm/overcommit_memory
```

### Memory Commit Statistics

```bash
grep -E 'CommitLimit|Committed_AS' /proc/meminfo
```

## Important Distinctions

- Cache Miss: Requested data is missing from a cache.
- TLB Miss: Required address translation is not cached.
- Page Fault: Current mappings or permissions cannot satisfy a memory access.
- Virtual memory size is not physical memory usage.
- Virtual memory is not swap.
- Page faults are not necessarily errors.
- Physical memory locations may change without changing virtual addresses.