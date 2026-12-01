Its an sign for the CPU, stop for a moment something important happened. 

- What if there is no Interrupts?
	Then the CPU should always asking if is there happening something or not
	like: Whats up keyboard, mouse, usb?
	Its a lot of wasted time (polling)
	
-  Interrupt
	CPU working -> mouse move -> interrupt -> Interrupt handler -> Back to work
	more effective.

- Save state
	When interrupts arrive, the CPU or OS, save current state data s,
	from the registers
	- Program Counter
	- Stack Pointer
	- Important registers
	- Flags
	later the CPU can continue the work at the exact state

- Interrupt Handler
	The CPU give the control to a special code part ->
	**Interrupt Handler**
	job, forex: key button push -> read out -> give it to the OS
	- Hardware Interrupt: keyboard, mouse, network card, ssd, usb, timer
	- Software interrupt: The program sending it, forex:
		The linux user programs ask with system calls for services from the kernel.
		Old days there was software based interrupt codes, but nowadays using the x86-64
		special CPU instructions like **syscall**. The purpose is the same, the program give the control to the kernel.

- Return
	If its done the CPU restores the saved registers: program counter -> continue
	The program often didnt even know that there was an interruption.

- Linux view

		- cat /proc/interrupts
	Here you can see how many interrupt calls arrived from different devices. 

