The clue is in the name. This library is perfect for **io bound** processes eg where the application has to wait for web requests, file system operations or database reads.  
  
### Generators
Generators yield values, pause and retain state  
  
### Coroutines
Are like generators, but in reverse. They are a member of the `awaitable` type and they consume data eg.  
```
async def foo():
   await asyncio.bar  
   return eggs
```  
so the `await` means that the code has to pause and wait for this line to complete, this is likely to be the IO bound step
... but the `async` before the function definition says that other processes can continue while this function works in parallel and `foo` is now a **coroutine object**.  
  
but now every function that calls this one must also `await`  
  
until we reach the **event loop** which looks like this  
`asyncio.run(main())`  
  
## RealPython
  
[https://realpython.com/courses/python-3-concurrency-asyncio-module/](https://realpython.com/courses/python-3-concurrency-asyncio-module/)  
  
[https://realpython.com/courses/speed-python-concurrency/](https://realpython.com/courses/speed-python-concurrency/)
  
## Documentation
  
### Coroutines
[https://docs.python.org/3/library/asyncio-task.html#coroutines](https://docs.python.org/3/library/asyncio-task.html#coroutines)
  
### Running an asyncio Program
[https://docs.python.org/3/library/asyncio-task.html#running-an-asyncio-program](https://docs.python.org/3/library/asyncio-task.html#running-an-asyncio-program)
  
### Running tasks concurrently
[https://docs.python.org/3/library/asyncio-task.html#running-tasks-concurrently](https://docs.python.org/3/library/asyncio-task.html#running-tasks-concurrently)




