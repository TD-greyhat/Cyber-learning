Its a really fast memory right next to the CPU that making often used data available.

-  Categories
	-  L1 cache: 
		-  smallest
		-  fastest
		-  only 1/core
	-  L2 cache:
		-  bigger
		-  a bit slower
		-  mainly 1/core
	-  L3 cache
		-  bigger than L2
		-  slower than L1 & L2
		-  Usually all the cores share 1

-  Cache Hit/Miss
	- Cache Hit when the data is in the cache
	- Cache miss when not -> then the CPU should get the data from the RAM.
	If the cache bigger, there is a bigger chance to the cache Hit.

-  Cyber security view
	Its important, bcouse bigger attack like (spectre & meltdown) partly 
	using the cache behave to infer data that normally have no access.