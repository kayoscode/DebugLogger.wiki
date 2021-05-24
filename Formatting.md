Each type has different formatting options

Each option can be written in any order as long as it doesn't combine seamlessly into another token type such as a number or identifier

Formatting options can be applied to variables and parameters in the exact same way

Apply formatting options in the following syntax

Formatting options for each type
* Char
  * '^' capitalizes the character
  * '$' lowercases the character
  * '>' aligns the character right
  * 'number' sets the min number of spaces it will take up. It will print spaces before or after the character is printed depending on the right alignment.
  ```
  logger.trace("{^>10char}", 'c');
  //prints 10 spaces right aligned and a capital C
  ```
* Int (works for both 32 and 64 bit ints)
    * '>' aligns the integer right
    * 'number' prints that number of spaces min
    * 'x' prints number in lower case hex
    * 'X' prints number in upper case hex
    * 'b' prints the number in binary
    * '+' indicates the number is unsigned (mainly for variables which don't have an unsigned type). It can ALSO be used for signed parameters, but it doesn't make any sense to do that
    * '0' fills zeros before or after the integer to fill the number of spaces based on right alignment. NOTE this one can interfere with the space, so put it before that formatter. It can also be placed after everything if you include a space.
    ```
    logger.trace("{08x+int}", -1); //zeroes are filled in after the hex unsigned integer taking up 8 spaces.

    //notice how the 0 specifier is before the number of spaces. The unsigned specifier can be anywhere. Because it's printing hex, the unsigned specifier doesn't do anything as hex is always positive.
    ```
* Float (works for both 32 bit and 64 bit floats) -> all float parameter are 64 bit
    * '>' align text right
    * 'number1.number2': number1 specifies the min number of total spaces the float can take up. number2 specifies the number of decimal places to round and print.
    * '0' works in the exact same way as integers
    ```
    //prints a float with 2 decimal spaces of precision
    logger.trace("{.2float}", 12.1225);

    //prints a float with 2 decimal spaces of precision, but with a couple of zeros after
    logger.trace("{010.2f}", 12.1235);
    ```
* String (works for both parameters and varaibles)
    * '^' specifies upper case
    * '$' species lower case
    * '>' specifies right alignment
    * 'number' the number of spaces before or after the text
    ```
    //prints the text right aligned with 100-strlen spaces preceding it
    logger.trace("{100>string}", "this is text to print");
    ```
