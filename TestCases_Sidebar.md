0 read data request to L1 data cache

1 write data request  to L1  data  cache

2 instruction fetch (a read request  to L1 instruction cache)

3 invalidate command from L2 

4 data request from L2 (in response to snoop)

8 clear the cache and reset all state (and statistics)

9 print contents and state of the cache (allow subsequent trace activity)


Feel free to edit test cases:

Mode 0 (read):
1. L1 - Instr/Data Cache Hit
2. L1 - Instr/Data Cache Miss
     2.a. 

1. L1 - Instr/Data Cache Hit
2. L1 - Instr Cache Miss 
    2.a. L1 - Instr Cache Empty - Check for inclusive - Read to L1 Cache means - L2 needs to be updated with same addr
    2.b. L2 - Instr Cache Miss - Eviction process:
         2.b.1 - Write Back the evicted to L2 if modifie

3. L1 - Data Cache Miss
    3.a.

               