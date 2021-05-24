## Variables:
Variables can be accessed by using [varname]
```
logger.trace("[variableName]");
```
That will print out the variable name and remove the brackets.

A variable name must start with a letter or underscore. After that, it can include digits or letters/underscores

VARIABLES ARE CASE SENSITIVE

Please note that using formatters that start with a letter must have a space if placed before a number or identifier or they will not work properly
because they conflict.

When accessed, variables are case sensitive and must be lower case

### Variable types:
1. CHAR: a single 1 byte integer printed as a character
2. INTEGER32: a 32 bit integer 
3. INTEGER64: a 64 bit integer
4. FLOAT32: a 32 bit float (float)
5. FLOAT64: a 64 bit float (double)
6. STRING: internal strings are stored with std::string and not a char pointer

Variables can be both internal and external. Internal variables are set by the system and cannot be deleted, but they can be accessed from anywhere (including the prefix)

List of internal variables:
1. th: total program time in hours
2. tm: total program time in minutes
3. ts: total program time in seconds
4. tl: total program time in milliseconds
5. ti: total program tiem in microseconds
6. eth: time elapsed since last message hours
7. etm: time elapsed since last message minutes
8. ets: time elapsed since last message seconds
9. etl: time elapsed since last message milliseconds
10. eti: time elapsed since last message microseconds
11. pn: name of the program (can be set externally)
12. tn: name of the trace level
13. wn: name of the warning level
14. en: name of the error level
15. cn: name of the critical level
16. ln: name of the current level (useful when creating generic prefix)
17. dmc: count of debug messages (all levels included)
18. tmc: count of trace messages sent
19. wmc: count of warning messages sent
20. emc: count of error messages sent
21. cmc: count of critical messages sent
21. lmc: count of messages sent on the current level
22. bs: the character backslash: '\'
23. lbk: the character left bracket: '['
24. rbk: the character right bracket: ']'
25. lbc: the character left brace: '{'
26. rbc: the character right brace: '}'

External variables can be created by the programmer. To do so, you need the variable and a pointer. 
Undefined functionality if the variable goes out of scope and you try to use it in the debugger later!

```
int variable = 10;
logger.addVariable("variableName", &variable, DebugVarType::INTEGER32);

//the variables can be used the same exact way as internal variables
logger.trace("using internal variable [variableName]");
```

MAKE SURE THAT YOU USE THE RIGHT TYPE FOR THE VARIABLES OR ITS UNDEFINED FUNCTIONALITY

Variables can be used in the prefix, but parameters cannot
