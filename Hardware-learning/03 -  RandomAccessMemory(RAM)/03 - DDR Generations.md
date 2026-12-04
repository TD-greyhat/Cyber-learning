
## SDRAM

Synchronous Dynamic Random Access Memory.

- Memory operations are synchronized with a clock signal.
    
- Uses DRAM memory cells.
    
- Requires periodic refresh.
    
- DDR memory is a type of SDRAM.
    

## SDR vs. DDR

### SDR (Single Data Rate)

- One data transfer per clock cycle.
    

### DDR (Double Data Rate)

- Two data transfers per I/O clock cycle.
    
- Transfers data on rising and falling clock edges.
    
- Higher transfer rate at the same I/O clock frequency.
    

## MHz vs. MT/s

- **MHz:** Million clock cycles per second.
    
- **MT/s:** Million data transfers per second.
    
- **GB/s:** Gigabytes transferred per second.
    

### DDR4-3200 Example

- I/O clock frequency: 1600 MHz.
    
- Transfers per cycle: 2.
    
- Effective transfer rate: 3200 MT/s.
    

## DDR Generations

| Generation | Transfer Rate   | Nominal Voltage |
| ---------- | --------------- | --------------- |
| DDR        | 200–400 MT/s    | 2.5 V           |
| DDR2       | 400–1066 MT/s   | 1.8 V           |
| DDR3       | 800–2133 MT/s   | 1.5 V           |
| DDR4       | 1600–3200 MT/s  | 1.2 V           |
| DDR5       | 3200–6400+ MT/s | 1.1 V           |

Representative specifications; actual configurations may vary.

## Generational Improvements

- Higher transfer rates.
    
- Higher storage density.
    
- Improved energy efficiency.
    
- Increased memory capacity.
    
- Improved memory parallelism.
    

## DDR5 Architecture

- Increased number of memory banks.
    
- Improved memory parallelism.
    
- Two independent 32-bit subchannels per standard DIMM.
    
- On-module Power Management Integrated Circuit (PMIC).
    
- On-die ECC.
    

On-die ECC is not equivalent to system-level ECC.

## Memory Bandwidth

The amount of data transferred per unit of time.

### Formula

Bandwidth (MB/s) = Transfer Rate (MT/s) × Data Bus Width (bytes)

### DDR4-3200 Example

- Data bus width: 64 bits (8 bytes).
    
- Transfer rate: 3200 MT/s.
    
- Theoretical bandwidth: 25.6 GB/s.
    

## Bandwidth vs. Latency

- **Bandwidth:** Amount of data transferred per unit of time.
    
- **Latency:** Time required to complete a memory access.
    
- Higher bandwidth does not necessarily mean lower latency.
    

## Compatibility

Different DDR generations are not interchangeable.

Compatibility depends on:

- CPU and Integrated Memory Controller.
    
- Motherboard memory slots.
    
- Electrical requirements.
    
- Communication protocols.
    
- BIOS/UEFI support.
    

## Memory Profiles

### JEDEC

- Standard memory specifications.
    

### XMP (Extreme Memory Profile)

- Intel memory performance profile technology.
    

### EXPO (Extended Profiles for Overclocking)

- AMD memory performance profile technology.
    

Profiles may configure:

- Transfer rate.
    
- Memory timings.
    
- Operating voltage.
    

## Troubleshooting

Unstable memory configurations may cause:

- Application crashes.
    
- System crashes.
    
- Boot failures.
    
- Data corruption.
    

Memory overclocking may require stability testing.