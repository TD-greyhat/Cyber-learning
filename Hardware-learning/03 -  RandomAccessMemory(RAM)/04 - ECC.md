
## Memory Errors

Unintended changes in stored memory data.

### Soft Errors

- Temporary memory errors.
    
- Do not necessarily involve physical damage.
    
- May result from radiation, electrical disturbances or voltage fluctuations.
    

### Hard Errors

- Persistent or recurring memory errors.
    
- Associated with physical hardware defects.
    
- May require hardware replacement.
    

## Parity Bit

An additional bit used for error detection.

### Even Parity

- Total number of set bits must be even.
    

### Odd Parity

- Total number of set bits must be odd.
    

### Limitations

- Detects single-bit errors.
    
- Cannot identify the incorrect bit.
    
- Cannot correct errors.
    
- May fail to detect an even number of bit errors.
    

## ECC (Error Correction Code)

- Uses additional check bits.
    
- Detects memory corruption.
    
- Corrects certain memory errors automatically.
    
- Commonly implemented through the memory controller.
    

### Common Configuration

- 64 data bits.
    
- 8 ECC check bits.
    
- 72 bits in total.
    

## SECDED

Single Error Correction, Double Error Detection.

- Corrects single-bit errors within a codeword.
    
- Detects double-bit errors within a codeword.
    
- Detection of larger errors is not guaranteed.
    

## Error Classification

### Correctable Error (CE)

- Detected and corrected by ECC.
    
- May be logged by the system.
    
- Does not necessarily interrupt program execution.
    

### Uncorrectable Error (UE)

- Detected but cannot be reliably corrected.
    
- May cause process termination, memory page offlining or system failure.
    

### Silent Data Corruption (SDC)

- Undetected corruption of stored or processed data.
    
- May compromise data integrity without visible system errors.
    

## ECC Hardware Requirements

- ECC-capable memory modules.
    
- Compatible CPU and memory controller.
    
- Compatible motherboard.
    
- BIOS/UEFI support.
    

## Common Use Cases

- Database servers.
    
- Cloud infrastructure.
    
- Virtualization hosts.
    
- Scientific computing.
    
- Financial systems.
    
- Critical infrastructure.
    

## DDR5 On-die ECC

- Operates internally within the DRAM chip.
    
- Corrects certain internal memory cell errors.
    
- Does not provide system-level memory channel protection.
    
- Not equivalent to traditional system-level ECC.
    

## Memory Scrubbing

- Periodically checks memory contents.
    
- Detects and corrects supported errors.
    
- Writes corrected data back to memory.
    
- Reduces the risk of accumulating multiple bit errors.
    

## Refresh vs. Scrubbing

### Refresh

- Restores electrical charge in DRAM cells.
    
- Does not verify data integrity.
    

### Scrubbing

- Verifies stored data using ECC.
    
- Corrects errors within the capabilities of the ECC mechanism.
    

## Linux Perspective

### EDAC

Error Detection and Correction.

- Linux kernel subsystem.
    
- Reports supported hardware errors.
    
- Provides memory error counters on compatible systems.
    

### Commands

- `sudo dmidecode --type memory`
    
- `sudo journalctl -k | grep -Ei 'edac|ecc|mce'`
    
- `ls /sys/devices/system/edac/mc/`
    

### Error Counters

- `ce_count`: Correctable Error Count.
    
- `ue_count`: Uncorrectable Error Count.
    

Availability depends on hardware and driver support.

## Security Perspective

- Improves memory integrity.
    
- Improves system reliability and availability.
    
- Reduces the risk of silent data corruption.
    
- May mitigate certain Rowhammer-induced errors.
    
- Does not provide complete protection against memory attacks.
    
- Does not provide encryption or cryptographic authentication.