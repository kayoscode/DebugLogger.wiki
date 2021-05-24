## Prefix:
the prefix is just text that is printed out before each debug message. To set the prefix, call the setPrefix function and pass the input string.

```
DebugLogger logger;
logger.setPrefix("This is a prefix: ");
```
Every time you call a log function, it will print that prefix.

Prefixes are unable to use [parameters](https://github.com/youngbrycecode/DebugLogger/Parameters), but they can use [variables](https://github.com/youngbrycecode/DebugLogger/wiki/Variables). They can use both internal and external variables as well as [sub-formats](https://github.com/youngbrycecode/DebugLogger/wiki/Subformats):

Example of using variables:
```
//prints the name of the current logger level when a message is logged
logger.setPrefix("[ln]");
```

Example of using sub-format
```
//prints a prefix with a sub-format everytime a message is logged
logger.setPrefix("[20>'This is a [10>^'subformat]!:]");
```