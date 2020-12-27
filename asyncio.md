The clue is in the name. This library is perfect for **io bound** processes eg where the application has to wait for web requests, file system operations or database reads.  
  
### Generators
Generators yield values, pause and retain state  
  
### Coroutines
Are like generators, but in reverse. They consume data eg.  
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
