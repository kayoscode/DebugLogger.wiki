## Printing out [, ], {, }, and \
To print out the special characters, it must be escaped with a backslash. Given that C++ automatically escapes '\\' to '\', to write an escape, simply use the double backslash. To print out a backslash, use four backslashes: '\\\\'
```
//prints: This are some braces in a sub format: {}[]}{][\
logger.trace("This are some braces in a sub format: ['\\{\\}\\[\\]\\}\\{\\]\\[]\\\\");
```

Alternatively, each of these characters can be accessed with parameters, and there are default internal variables for each one.
```
//prints left and right braces
logger.trace("[lbc][rbc]");
logger.trace("{char}{char}", '[', ']');
```
Learn more about internal [variables](https://github.com/youngbrycecode/DebugLogger/wiki/Variables)