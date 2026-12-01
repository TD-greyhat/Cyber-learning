Instruction and execution cycle that the CPU execute with each instructions.
Get and instruction -> understand -> execute -> store the results -> next instruction
Do it biilion times /sec

-  The 4 main steps
	- Fetch
		Bring the instructions. 
		The CPU searching for the next instruction, from the cache/RAM
	- Decode
		The CPU understanding the instructions (CU)
		- What to do
		- What parts should do
		- Do we need the ALU?
	- Execute 
		The ALU now working, doing its job.
	- Write back
		Need to save the results.
		ALU -> Register or cache, later if its necessary RAM

-  Linux view
	The Linux just start a program, didn't run it directly,
	the CPU who executes the program instructions.
	The kernel just organize which program should go next for the CPU.

- Cyber security view
	A lot of attack try to manipulate this cycle.
	- execute malicious instruction 
	- buffer overflow
	- speculative execution(Spectre)