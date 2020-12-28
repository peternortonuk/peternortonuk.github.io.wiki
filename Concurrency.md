Concurrency, or parallelism, is doing multiple computation tasks at a time  
* Computing workloads are often I/O bound  
* Computers have multiple processors  
***
  
Python provides three standard libraries for concurrency:  
`threading`  
`asyncio`  
`multiprocessing`  
***  
  
Definitions:  
* Deadlocks: two or more components waiting on each other eg  thread 1 starts downloading but gets interrupted then thread 2 tries to start downloading but the session object wasn’t done 
* Race condition: two threads have interleaving access to a single shared object, overwriting each other’s results
***
    
Concurrent programs can often be categorized into three parts:
* Producer: component that produces data
* Worker: computation component that does work
* Consumer: component that consumes data 

