Installing this library is simple because it's a header only library. 

It can be used in any target C++ project with guaranteed functionality on both windows and linux.

Copy the headers DebugLogger.h and Timer.h into your project and be sure to add them to the include path if necessary. After that, you can simply build and run.

To add the logger to the program, I would recommend creating a logger in a global state so it can be accessed from anywhere in the program. To create the logger, use this code:
```
#include "DebugLogger."

...
{
    DebugLogger logger; //constructor doesn't need arguments
}
```

Once the logger is created, you can set a [prefix](https://github.com/youngbrycecode/DebugLogger/wiki/Prefix). If you don't a useful default one is provided in the constructor. Alternatively, you can set one for each 
[level](https://github.com/youngbrycecode/DebugLogger/wiki/Levels) individually.

```
logger.setPrefix("your prefix text and format");
```

Optionally, to set the prefix at each layer:
```
logger.setPrefix("your prefix text and format", Level::LEVEL...);
```

Now you can start logging text. Choose your output stream. 
First choose to enable or disable [colors](https://github.com/youngbrycecode/DebugLogger/wiki/Colors)

Then choose the level. This will likely be different between build types. If the internal level in the logger is set to trace, it will only print trace messages. If it's set to warning, it will print warning and trace. If it's set to error, it will print everything below that, etc.

The default level is LEVEL_CRITICAL_ERROR which means it will print every error message
```
logger.setLevel(Level::...);
```

Now you can log text to the debugger with the various methods.
```
logger.trace("string format"); //prints a trace message to current output buffer
logger.warning("string format"); //prints a warning message to current output buffer
logger.error("string format"); //prints an error message to current output buffer
logger.critical("string format"); //prints a critical message to current output buffer
```

Alternatively, you can choose to pass the buffer to output to in a separate log method:
```
logger.traceToStream(yourOstream, "format", ...);
//this can be done for each level
```

And there you have it, a simple and powerful debug logger which can suit the needs of most programs