A really small and fast memory, the ALU nearly all the time use this.

-  General Purpose Registers(GPR)
	General purpose registers
	- integers
	- addresses
	- temporary results
	forex: R1=2 R2=3
	
-  Program Counter(PC)
	Shows where is the next instructions
	forex: PC = 102 -> this is the next address 
	
-  Instruction Register(IR)
	After the fetch reads in the instruction, it goes here
	forex: ADD R2, R2
	Next the Decode will read this
	
-  Stack Pointer(SP)
	Pointing to the top of the instruction stack.
	
-  Flags Register
	Helping for the decision making, its store signals like:
		zero flag = 1
		10 > 3
		
-  Linux view
	When the Linux interrupt a process (context, switch),
	the kernel saves the processor important registers.
		Why?
	Becouse later it should continues where its stopped.
	
-  Cyber security view
	Registers can have sensitive datas:
	- memory addresses
	- authentication key parts
	- data while password processing
	- return addresses 
	thats why a lot of exploit and debugger examines the registers.