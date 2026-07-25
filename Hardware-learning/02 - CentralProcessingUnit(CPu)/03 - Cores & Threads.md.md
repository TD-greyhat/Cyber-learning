Back then the CPU had 1 core, so it could done only 1 command line at time,
and it should changing fast between the tasks.

-  Core
	Its like a separated mini CPU in the CPU.
	1 core do 1 command line at time, more do more.

-  Thread
	Thread is not physical, its an execution line, separate running command line.
	The programs can have:
	-  1 thread
	-  4 thread
	-  100 thread or more ...

-  SMT/Hyper-Threading
	Its the same mechanic
	One core but 2 or more thread function.
	The core giving the performance, the thread make the work more logical
	and better distributed.

-  Linux view 
	The linux view the SMT threads as a separated logical CPUs.
	forex:. lscpu ->  - CPU(s): 12
				 -  Core(s) per socket: 6
				 -  Thread(s) per core: 2

-  Cyber security view
	Pentest of researching tasks:
	- virtual machines 
	- examination of multiple tools
	- password guessing
	- analyzes big logfiles