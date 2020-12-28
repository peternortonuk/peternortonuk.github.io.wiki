
There is a Global Interpreter Lock (GIL)  
* threads allow you to time slice your computation, doing processing work while waiting
* the GIL ensures only one thread controls the interpreter at a time
***
  
* Memory is shared across threads
* There is overhead creating threads
* There is overhead switching between threads
* Too many threads means code spends all its time managing threads
***
  
[https://docs.python.org/3/library/threading.html](https://docs.python.org/3/library/threading.html)  
[https://realpython.com/intro-to-python-threading/](https://realpython.com/intro-to-python-threading/)  
[https://realpython.com/lessons/threading-python-overview/](https://realpython.com/lessons/threading-python-overview/)  
***
  
## Example  
  
a single thread  
```
x = threading.Thread(target=thread_function, args=(1,))
x.start()
```
Here you’re telling the Thread to run thread_function() and to pass it 1 as an argument.
  
## Example
  
multiple threads  
```
with concurrent.futures.ThreadPoolExecutor(max_workers=3) as executor:
   executor.map(thread_function, range(3))
```
The end of the with block causes the ThreadPoolExecutor to do a `.join()` on each of the threads in the pool. It is strongly recommended that you use `ThreadPoolExecutor` as a context manager when you can so that you never forget to `.join()` the threads.
***
    
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/N-WORKERS%20PATTERN.PNG)
