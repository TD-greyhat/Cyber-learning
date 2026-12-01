

The CPU has different privilege levels to control what programs are allowed to do.

- **Why do we need privilege levels?**

	- Programs should not have unrestricted access to hardware.
    - One program should not be able to access another program's memory. 
    - Critical system operations must be protected.
    - The Operating System controls access to hardware and system resources.
        
- **User Mode**
    
    - Normal applications run in User Mode.        
    - Limited privileges.
    - Cannot directly execute privileged CPU instructions.
    - Cannot freely access hardware or kernel memory.
    - Must request operating system services through System Calls.
    - Example: browser, text editor, Python application.
        
- **Kernel Mode**
    
    - The Operating System kernel runs in Kernel Mode.
    - Has access to privileged CPU instructions.
    - Manages memory, processes, hardware and system resources.
    - Hardware drivers commonly run in Kernel Mode.
    - Has much greater privileges than normal applications.
        
- **System Calls**
    
    - Applications need operating system services.
    - They request these services through System Calls.
    - Example: open(), read(), write().
    - The CPU switches from User Mode to Kernel Mode.
    - The kernel performs the requested operation.
    - The CPU returns to User Mode.
        
- **Mode Switching**
    
    - User Mode -> System Call -> Kernel Mode
    - Kernel performs the requested operation.
    - Kernel Mode -> Return -> User Mode
        
- **Privileged Instructions**
    
    - Special CPU instructions that require Kernel Mode.
    - Normal applications cannot execute them directly
    - If a User Mode program attempts to execute one, the CPU generates an exception.
    - The Operating System handles the exception.
        
- **Security Perspective**
    
    - Privilege levels provide isolation between applications and the kernel.
    - They prevent normal applications from directly controlling critical hardware.
    - A vulnerability that allows an attacker to execute code in Kernel Mode can be extremely dangerous.
        

Kernel-level access can give an attacker extensive control over the system.
