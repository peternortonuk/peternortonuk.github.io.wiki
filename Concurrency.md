Concurrency, or parallelism, is doing multiple computation tasks at a time  
* Computing workloads are often I/O bound  
* Modern computers have multiple processors  
***
  
Python provides three standard libraries for concurrency:  
`threading`  
`asyncio`  
`multiprocessing`  
***  
  
Definitions:  
* Deadlocks: two or more components waiting on each other eg  thread 1 starts downloading but gets interrupted then thread 2 tries to start downloading but the session object wasn’t done 
* Race condition: blahh
***
    
Concurrent programs can often be categorized into three parts:
* Producer: component that produces data
* Worker: computation component that does work
* Consumer: component that consumes data 

