Sub-formats allow you to apply formatting options to a formatting options to individual pieces of formatted text within a format. That is a simpler concept than it sounds. It just means that you can have a format inside of another format.

It essentially takes the output of the sub-format and applies formatting options to it before printing it out.

To use sub-formats, you have to use the variable access syntax with an open and close curly brace "[]". Instead of giving an variable name, you specify the formatting options, then add one single-quote. After that single quote, include the sub-format.
Any variable name put in where the formatting arguments are will not be printed, only the formatting string and its corresponding formats
```
['sub format]
```

The sub-format is terminated with the closing curly bracet, so you don't need a double quote.

writing sub formats is simple, use code like the following
```
//prints: normal formatting Sub FORMAT
logger.trace("Normal formatting ['Sub {^str}]", "format");
```