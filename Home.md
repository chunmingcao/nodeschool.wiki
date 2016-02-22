Welcome to the nodeschool wiki!


## process.nextTick(callback[, arg][, ...])  
callback Function   
Once the current event loop turn runs to completion, call the callback function.   

Note: the nextTick queue is completely drained on each pass of the event loop before additional I/O is processed. As a result, recursively setting nextTick callbacks will block any I/O from happening, just like a while(true); loop.

## EventEmitter Asynchronous vs. Synchronous  
The EventListener calls all listeners synchronously in the order in which they were registered. This is important to ensure the proper sequencing of events and to avoid race conditions or logic errors. When appropriate, listener functions can switch to an asynchronous mode of operation using the setImmediate() or process.nextTick() methods