
The CPU provides hardware mechanisms to protect memory, applications and the operating system.

- **Memory Protection**    
    - Prevents unauthorized memory access.
    - The MMU (Memory Management Unit) manages virtual-to-physical memory address translation and access permissions.
    - Memory pages can have different permissions:
        - Read
        - Write
        - Execute
    - Unauthorized access can generate a CPU exception.
        
- **NX Bit (No Execute)**
    - Also called XD (Execute Disable) by Intel.
    - Prevents code execution in memory regions marked as non-executable.
    - Helps protect against certain code injection attacks.
    - Does not prevent every type of code execution attack.
        
- **SMEP (Supervisor Mode Execution Prevention)**
    - Prevents Kernel Mode from executing code in User Mode memory pages.
    - Helps protect the operating system kernel.
        
- **SMAP (Supervisor Mode Access Prevention)**
    - Restricts Kernel Mode access to User Mode memory pages.
    - Helps prevent unauthorized memory access.
        
- **Speculative Execution**
    - The CPU predicts future execution paths to improve performance.
    - Executes instructions before knowing whether they are actually needed.
    - Incorrect predictions are discarded, but some microarchitectural side effects may remain.
        
- **CPU Security Vulnerabilities**
    - Spectre: exploits speculative execution to expose sensitive information.
    - Meltdown: exploited certain CPU implementations to access protected kernel data through speculative execution.
    - Cache timing can reveal information through execution-time differences.
        
- **Security Perspective**
    - Hardware security mechanisms work together with the Operating System.
    - No single mechanism can prevent every attack.
    - CPU vulnerabilities can affect the security of the entire system.