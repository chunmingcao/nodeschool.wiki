Welcome to the nodeschool wiki!

## Philip Roberts: What the heck is the event loop anyway?
https://www.youtube.com/watch?v=8aGhZQkoFbQ

## What is the JavaScript Event Loop?
http://altitudelabs.com/blog/what-is-the-javascript-event-loop/

## process.nextTick(callback[, arg][, ...])  
callback Function   
Once the current event loop turn runs to completion, call the callback function.   

Note: the nextTick queue is completely drained on each pass of the event loop before additional I/O is processed. As a result, recursively setting nextTick callbacks will block any I/O from happening, just like a while(true); loop.

## EventEmitter Asynchronous vs. Synchronous  
The EventListener calls all listeners synchronously in the order in which they were registered. This is important to ensure the proper sequencing of events and to avoid race conditions or logic errors. When appropriate, listener functions can switch to an asynchronous mode of operation using the setImmediate() or process.nextTick() methods

## What is the Execution Context & Stack in JavaScript?  
http://davidshariff.com/blog/what-is-the-execution-context-in-javascript/  

## JavaScript’s ‘this’ Keyword
http://davidshariff.com/blog/javascript-this-keyword/#first-article

## JavaScript Inheritance Patterns  
http://davidshariff.com/blog/javascript-inheritance-patterns/#first-article

## Futures and Promises in JavaScript
http://davidshariff.com/blog/futures-and-promises-in-javascript/#first-article

## Identifier Resolution and Closures in the JavaScript Scope Chain
http://davidshariff.com/blog/javascript-scope-chain-and-closures/#first-article

## Chaining Variable Assignments in JavaScript: Words of Caution
http://davidshariff.com/blog/chaining-variable-assignments-in-javascript-words-of-caution/#first-article
