## Parameters:
Parameters are used in much the same way as variables, but they are given types instead of names. They are accessed with {} instead of []

Using parameters:
```
logger.trace("{int} {float}", 10, 10.12); //will print 10 to the screen
```

Each parameter type has multiple names that can be used interchangably with no change to the output.
Some are more explicit than others, but others are the same as printf to make it faster to write.

Types
1. char
2. 32 bit integer (signed / unsigned)
3. 64 bit integer (signed / unsigned)
4. float
5. string

* Char pneumonics:
    1. char
    2. ch
    3. c

* 32 bit signed integer pneumonics
    1. int
    2. i
    3. d

* 32 bit unsigned integer pneumonics
    1. uint
    2. ui
    3. u

* 64 bit signed integer pneumonics:
    1. long
    2. llu

* 64 bit unsigned integer pneumonics:
    1. ulong
    2. ul

* Float pneumonics:
    1. float
    2. flt
    3. f

* String pneumonics:
    1. string
    2. str
    3. s

For parameters, strings are passed as const char*, so if using std::string, using std::string.c_str()
