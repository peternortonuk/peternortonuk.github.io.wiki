
There is a Global Interpreter Lock (GIL)  
* threads allow you to time slice your computation, doing processing work while waiting
* the GIL ensures only one thread controls the interpreter at a time
***