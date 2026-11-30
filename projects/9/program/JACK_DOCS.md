# Jack Documentation

Analysis of the Jack programming language based on the provided files. 

## Types

Variables must be declared as a specific type before they initialized and used. There are three primitive types...

- `int` - a 16-bit signed integer
- `char` - a character, stored as a 16-bit unsigned integer
- `boolean` - true or false, stored as a 16-bit signed integer. -1 is true, 0 is false

Variables may also be declared as a class, such as a `String` or `Array`. 


## Keywords

### do

do does the provided function without returning any values or performing any assignment. 

```
do Output.printString("Hello World!"); // prints Hello World!
```

### var

var is used to declare a variable. It may be used in initializing primitive types and classes. 

```
var int i, sum; // declares i and sum to be integers
var Array a; // declares a to be an Array
```

### let

let is used in variable assignment and may only be used after a variable has already been declared.

```
let i = 0; // set variable i to be 0
let sum = sum + a[i]; // set sum to be sum plus an element in an array
```

### while

Literally the same as java. 

### function

function {return type} {name}({arguments}), similar to java and behaves like static methods in java. 

### static

Declares a static variable. 

### return

returns from the function.

### class

declares a class. 

### field

Declares an instance variable.

```
field int numerator, denominator; // makes two instances variable numerator and denominator attached to the class and declared as integers
```

### method

Declares a method attached to the instance of a class rather than the class itself. Similar to non-static methods in java.

### constructor

Declares a constructor.

### new

For initializing a new instance of a class using the constructor. 


## System Functions

### Output

Output is used for printing to the screen. 

- `Output.printString(String text)` - Prints the text to the screen.
- `Output.printChar(char c)` - Prints the character. 
- `Output.printInt(int i)` - Prints the integer. 
- `Output.println()` - Prints a new line to the screen for future printing.
- `Output.moveCursor(int x, int y)` - Move the cursor to the yth column of the xth row.
- `Output.backSpace()` - Moves the cursor one column back. 

### Keyboard

Keyboard is used for getting input from the user.

- `Keyboard.readLine(String text)` - Print the text and wait for the user to write a newline character, then return the user input. 
- `Keyboard.readInt(String text)` - Print the text and wait for the user to write an integer and press enter. Printing will continue on a new line. 
- `Keyboard.readChar()` - Wait until a key is pressed, return the key. 
- `Keyboard.keyPressed()` - Return the character of the currently pressed key. 

### Memory

Memory is used for accessing and writing to specific memory addresses. 

- `Memory.peek(int address)` - Return the value at the given RAM address. 
- `Memory.poke(int address, value)` - Write the value to the given RAM address. 
- `Memory.alloc(int size)` - Allocate an array of the specified size and return a reference to it. 
- `Memory.deAlloc(Object o)` - Deallocates the memory held by the object.

### Array

Arrays are for storing a variable number of variables.

- `Array.new(int length)` - Return a new array of size length.

- `a[i]` - Access the ith element of the array a. 
- `a.dispose()` - Deallocate the array. 

### Screen

Screen is used for drawing pixels to the screen. Columns are in ascending order from left to right, rows are in ascending order from top to bottom.

- `Screen.setColor(boolean color)` - Sets the color to draw to the screen, either 1 or 0.
- `Screen.drawPixel(int x, int y)` - Draws the pixel.
- `Screen.drawLine(int startX, int startY, int endX, int endY)` - Draws a line from the starting coordinate to the ending coordinate.  
- `Screen.drawRectangle(int startX, int startY, int endX, int endY)` - Draw a filled rectangle from the starting coordinate to the ending coordinate. 
- `Screen.drawCircle(int x, int y, int r)` - Draw a filled circle of radius r around the point. 
- `Screen.clearScreen()` - Clears the screen. 

### Math

Some useful math functions.

- `Math.abs(int x)` - Returns the absolute value of x.
- `Math.multiply(int x, int y)` - x * y, but you can also just do *
- `Math.divide(int x, int y)` - x / y, but you can just do /
- `Math.min(int x, int y)` - Return the lesser value
- `Math.max(int x, int y)` - Opposite of min
- `Math.sqrt(int x)` - Return the square root (or at least the integer part)

### String

Strings of characters

- `String.new(int maxLength)` - Returns a new string of length 0 that can contain at most maxLength characters
- `String.backSpace()` - Returns the backspace character.
- `String.doubleQuote()` - Returns the double quote character.
- `String.newLine()` - Returns the newline character. 

- `s.dispose()` - Deallocates the string
- `s.length()` - Returns the length of the string
- `s.charAt(int i)` - Get the char in the ith index
- `s.setCharAt(int i, char c)` - Set the char in the ith index
- `s.appendChar(char c)` - Add the char to the end of the string
- `s.eraseLastChar()` - Removes last character of string
- `s.intValue()` - Returns the integer value of the string from the start until a non-numeric character is found
- `s.setInt(int x)` - Set this string to hold a representation of the input integer. 

### Sys

Some execution things.

- `Sys.halt()` - Stop the program.
- `Sys.error(int errorCode)` - Print the error code and halt.
- `Sys.wait(int duration)` - Waits duration milliseconds. 