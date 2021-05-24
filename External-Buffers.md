## Output buffers
The output of the debugger can be sent to cout by default, or it can be sent to a different ostream.

That ostream can be anything from a file, to an sstream.

Printing to alternative stream
```
std::ofstream file("fileName.txt", std::ios::out);
logger.traceToStream(file, "This will go to a file buffer");
```

Sometimes it doesn't make sense to log to a specific buffer each time you print, and you might want to just use the individual log functions which don't take a buffer as a parameter. 

To do this, you can set an internal buffer using a pointer. Be sure to keep this pointer in scope throughout the lifetime of the debugger because it doesn't take ownership. 

```
//do not let this buffer go out of scope or it could have undefined functionality
std::stringstream outputBuffer;
logger.setTargetOutput(&outputBuffer);
logger.trace(...); //writes to the otuput buffer instead of cout

logger.setTargetOutput(&std::cout); //resets the buffer to cout
```

Of course, if you want to print to the console again, reset the buffer by passing a pointer to cout to the setTargetOutput function as shown above.