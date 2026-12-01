## Introduction to Programming

Every computing device has hardware (the physical part that handles processing), an operating system (lets people interact with the hardware), and programs or apps (dedicated to specific tasks).

Example: a smartphone does calls and texts, plus apps to take pictures, view pictures, record sounds, or play games. Each is a program, a specific task the computer enables.

### Machine Language and Programming Languages

Programmers write programs using commands the computer understands. Computers are dumb. They understand basic math (add, subtract, multiply, divide), and the language they get is machine language, a bunch of ones and zeros. Humans don't write machine language, so programming languages translate what we want into something the computer understands.

### Types of Languages

|Type|Details|
|---|---|
|Assembly|About the closest to machine code; still used; example: adding 2 + 3 gives 5|
|Compiled (higher level)|One line of special code, more English-like, replaces several lines of assembly; run through a compiler to create an application the device understands; examples: Java, C++|
|Query|SQL (Structured Query Language) runs queries on a relational database|
|Interpreted|Used constantly, such as in web browsers; example: JavaScript|

Compiler: a program that turns code written in a higher level language into an application the computing device understands.

## Programming more detailed

Making a peanut butter and jelly sandwich shows how programming works.

### Planning

- Flow chart: start with the goal; combine bread, peanut butter, and jelly to get the sandwich, then eat it
- Pseudocode: writing the step-by-step process in English before translating it into programming
- Pseudocode gives other programmers a roadmap, essential in a team (example: 10 programmers on one app)
- Computers are dumb or extremely literal, so pseudocode makes the discrete steps logical

### Objects, Constants, Variables

- Objects: bread, peanut butter, jelly, knife, spoon, plate
- Constants: won't change in the exercise (knife, spoon, plate; in the example also artisan bread, creamy peanut butter, plum jelly)
- Variables: can vary (type of bread, creamy or crunchy peanut butter, grape, plum, or orange marmalade jelly)

### Student Pseudocode Examples

|Student|Result|
|---|---|
|James|Too few steps (bread on plate, open peanut butter, put peanut butter on bread), won't end well|
|Martha|More detail (open bread, remove two slices, place on plate, open peanut butter, spread, open jelly), but skipped steps and got messy|
|Andre|Very specific steps, leaves nothing to chance, includes conditional statements (if the peanut butter is closed, open it and proceed to the next step)|

Computers don't do chance. They only do literally what they are told.

### Looping and Branching

- Looping: repeat a process (example: get a plate, get two slices, put bread on plate, repeat seven times)
- Branching: options in the process (example: after bread is on the plate, option 1 PB and J, option 2 bologna and cheese, option 3 tuna salad); each option is a branch

### Programming Terms

|Term|Meaning|
|---|---|
|Object|Construct that combines data and behavior (example: a file on your desktop, with properties you can view and actions like copy or move)|
|Constant|Something that won't change (example: pi)|
|Variable|Value that changes (example: X and Y in an equation)|
|Algorithm|Specific steps written in a proper programming language, including conditional statements and step-by-step procedures|
|Conditional statement|An if statement|

Process: use a flow chart for the big picture, pseudocode for easy-to-follow steps, then walk through to test the logic and see how the computer will respond.

## Expanded Software Development Concepts

### Data Types

Building blocks of a program.

|Type|Details|
|---|---|
|Char|Individual characters, letters and symbols|
|String|Many chars together, for words or sentences|
|Integer|Whole numbers (examples: 1, 42, -100)|
|Float|Numbers with decimal points (examples: 3.14, .05)|
|Boolean|True or false, like a light switch (on = true, off = false)|

### Boolean Operators

Booleans let software begin making decisions.

|Operator|True When|
|---|---|
|>=|A number is greater than or equal to another|
|<=|A number is less than or equal to another|
|==|Two values are equivalent|
|&&|Both values are true|
|\||Either value is true|

### Objects

Packages that hold both data and functions.

- Properties: describe the object (example: color, size)
- Attributes: give more detail
- Methods: actions the object can take
- Example: a car object has properties (color, model) and methods (start engine, brake)

### Comments and Documentation

- Comments: notes left in the code for yourself and others
- Comments explain what is happening without affecting how the program runs
- Good documentation helps everyone understand what the programmer was thinking when the code was written
