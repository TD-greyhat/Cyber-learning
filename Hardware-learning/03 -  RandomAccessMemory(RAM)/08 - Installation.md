
## Memory Form Factors

### DIMM

- Dual In-line Memory Module.
    
- Common in desktop computers and servers.
    

### SO-DIMM

- Small Outline DIMM.
    
- Common in laptops and compact computers.
    

### Soldered Memory

- Directly attached to the motherboard.
    
- Generally not replaceable through standard module installation.
    

## Memory Compatibility

Important compatibility factors:

- Form factor.
    
- DDR generation.
    
- Supported capacity.
    
- Transfer rate.
    
- Operating voltage.
    
- ECC support.
    
- Module type.
    

## Module Types

### UDIMM

- Unbuffered DIMM.
    
- Common in desktop computers.
    

### RDIMM

- Registered DIMM.
    
- Uses a register for address and command signals.
    
- Reduces electrical load on the memory controller.
    
- Common in servers.
    

## QVL – Qualified Vendor List

- List of memory configurations tested by the motherboard manufacturer.
    
- Unlisted modules are not necessarily incompatible.
    

## Physical Installation

- Power off and disconnect the system.
    
- Prevent electrostatic discharge.
    
- Select the correct DIMM slots.
    
- Align the module notch.
    
- Fully insert and secure the module.
    
- Verify memory recognition.
    

## ESD – Electrostatic Discharge

- Can damage electronic components.
    
- Avoid touching electrical contacts.
    
- Use appropriate antistatic precautions.
    

## Memory Training

Initialization and calibration of memory communication.

May involve:

- Memory timing configuration.
    
- Signal timing calibration.
    
- Reference voltage calibration.
    
- Read/write synchronization.
    
- Memory controller configuration.
    

Memory training may increase boot time after hardware or configuration changes.

## POST – Power-On Self-Test

- Hardware initialization and verification during startup.
    
- Memory initialization failures may prevent OS boot.
    

Possible failure symptoms:

- Black screen.
    
- DRAM debug LED.
    
- Beep codes.
    
- Repeated restarts.
    

## Troubleshooting

- Verify hardware compatibility.
    
- Check physical installation.
    
- Test individual memory modules.
    
- Test different supported slots.
    
- Restore stable BIOS/UEFI settings.
    
- Perform memory diagnostics.
    

### Variable Isolation

- Change one variable at a time.
    
- Compare test results.
    
- Narrow down potential failure sources.
    

## Linux Perspective

### Commands

- `free -h`
    
- `sudo dmidecode --type memory`
    
- `sudo lshw -class memory`
    

### Memtest86+

- Bootable memory diagnostic tool.
    
- Writes and verifies memory test patterns.
    
- Helps detect memory errors and instability.
    
- Successful tests do not guarantee complete system stability.