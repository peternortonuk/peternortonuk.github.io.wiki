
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
***
  
![](https://github.com/peternortonuk/peternortonuk.github.io/blob/main/images/N-WORKERS%20PATTERN.PNG)
