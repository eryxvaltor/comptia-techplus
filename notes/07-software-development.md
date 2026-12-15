## Programming Language Categories

Programmers write instructions in a language that looks somewhat like English. The categories differ in how the code is executed.

### Interpreted Languages 

The computer reads the developer's actual instructions as it executes them, using software called an interpreter designed for a specific language. Two subcategories:

| Subcategory | Details | Examples |
|---|---|---|
| Scripting languages | Used by administrators to automate actions on a computer and for general programming tasks | Perl, R, Python, Ruby, JavaScript, VBScript |
| Markup languages | Provide tags to mark up text documents | HTML (web pages), XML (exchange structured data between systems) |

How markup tags work:

- Tags appear in pairs
- The first tag has the instruction inside less than and greater than brackets
- The second tag is the same with a forward slash after the less than symbol
- Text between the two tags gets the formatting the tag indicates
- XML uses tags like HTML to name each data element

### Compiled Languages

The programmer runs a tool called a compiler on the program to produce an executable file. The executable holds machine language instructions. The user launches the executable instead of the source code.

- Examples: C, C++, Java, Go, Julia, Fortran

### Interpreted vs Compiled Example

- Interpreted (R in RStudio): line 1 stores 1 in a variable named counter; line 2 adds 1 to counter; each time you run a line it executes, so counter goes to 2, 3, 4
- Compiled (C hello world): running the source code directly gives an error; compile it with the GCC compiler, then run the executable from the command line to see "Hello world"
- Interpreted: the computer directly executes the source code
- Compiled: a compiler must first convert the source code into an executable file

### Other Categories

| Category | Details |
|---|---|
| Assembly | Lets programmers work directly with the hardware, bypassing compiled and interpreted languages; each processor type has its own assembly language; close to machine language but not the same; rarely written because it is difficult; used for specialized hardware such as embedded and IoT devices |
| Query | Used to ask questions of databases; main language is SQL (structured query language) |

Exam: know which language fits which category.

---

## Data Types

Each data object has a data type that tells the computer how to handle it. It is how the computer tells numbers, character strings, and other data apart in memory or on disk.

| Type | Details |
|---|---|
| Boolean | A single bit with two values: 0 (false) and 1 (true); used as flags; example: a "taxable" flag on products, 1 for taxable and 0 for not taxable; example: salaried flag on employees |
| Integer | Whole numbers without decimals or fractions (examples: 12, 3, -123) |
| Float (floating point) | Numbers with decimal places; precision = how many decimal places are allowed; more precision uses more memory |
| Char | A single character of text; one byte of memory in ASCII encoding |
| String | One or more characters strung together (word, sentence, paragraph); one byte per character |

### Numeric Data

- Measured quantities: items left in stock, weight, length of a boat
- Two subtypes: integers and floats
- Constants: numeric values that never change in code; used like variables

### String Data

- Used for small fields (names, addresses) up to large blocks of text
- Can be plain text (letters and symbols) or alphanumeric (digits mixed with letters and symbols)
- Numbers stored in a string can't be used in math, because the computer sees them only as text characters
- Zip codes: store them as text, because many start with 0 and a numeric type would drop the leading zero and give an invalid 4-digit value

Exam: understand the data types and pick the most appropriate one for a situation.

---

## Algorithms, Pseudocode, and Documentation

An algorithm is the step-by-step instructions a computer follows when executing code. Most of a developer's work goes into creating algorithms.

### Algorithm Example: Fahrenheit to Celsius

- Input: temperature in Fahrenheit
- Subtract 32
- Multiply the result by 5 and divide by 9
- Output: the Celsius equivalent

### Design Tools

| Tool | Details |
|---|---|
| Pseudocode | Plain English description of an algorithm that a developer can use as the basis for a program in any language |
| Flowchart | Helps programmers think through the logic of decisions |

Flowchart example, keeping a building between 65 and 70 degrees:

- Is the temperature greater than 70? Yes: turn on the air conditioning and end
- No: is it less than 65? Yes: turn on the heat and end
- No: within range, take no action and end

### Communication

Clear communication keeps code understandable for current team members and future developers.

| Tool | Details |
|---|---|
| Comments | Annotations in the code that the compiler or interpreter ignores; explain what the code does, why decisions were made, and steps that aren't obvious; syntax differs by language (example: Python uses a hash symbol) |
| Documentation | Usually a separate document for end users and developers; describes the software's functionality and API interfaces, how to use the software, and how other code interacts with it through an API; forms: text files, user manuals, online help pages |

---

## Variables, Arrays, and Constants

### Variables

Store information in memory under a descriptive name and let you reference it later in a script. They can hold integers, decimal numbers, boolean values, dates and times, character strings, and other information.

Example: cupcakes cost $2 with a 50% discount on Tuesdays.

- Set the cupcake price variable to 2
- Change it to half its current value
- Print the price: $1

When the interpreter runs a script, it substitutes the value stored in the variable's memory location for the variable name.

### Arrays

Store many related values together instead of creating a separate variable for each.

- Example: an array called ages with 10 elements, one per student
- Access an element by its position (example: the first element gives 16)
- Zero indexing: counting starts at 0, so a 10 element array has elements 0 through 9 (true of all the languages in this course)
- Change one element (example: increment the first student's age after a birthday)
- Apply an operation to the whole array (example: add one to every student's age)

---

## Conditional Execution and Loops

### If-Then-Else

Runs code only when logical conditions are met. This is Boolean logic.

- Check logical test 1; if true, run command 1 and finish
- If false, check test 2; if true, run command 2
- Continue through more tests (else if clauses)
- If every test is false, run the else clause
- Any number of else if clauses, and the else clause is optional
- Only one clause ever executes

Example by temperature:

| Temperature | Output |
|---|---|
| 95 | "It's very hot" |
| 75 | "It's somewhat hot" |
| 30 | "It's not hot" |

### Loops

Repeat a block of code more than once.

| Loop | Details |
|---|---|
| For loop | Creates a variable with a starting value, runs the code, adds one to the variable, repeats until the variable reaches the finish value; whether it runs once more at the finish value depends on the language; example prints 0 through 9 (maybe 10) |
| While loop | Repeats until a condition is no longer true, instead of a fixed number of times; the code modifies the variables checked in the condition; example: runs while i is greater than 90, starting at 100 |

---

## Functions

Reusable pieces of code that can be called many times.

- Without a function you copy and paste steps repeatedly; more typing, and an error must be fixed in many places
- Define a function by naming it, giving the code to run, and naming the input variables
- Example: a Fahrenheit to Celsius function; calling it with 50 returns 10, with 90 returns 32.2
- Can be used by one developer, shared within a team or company, or included in public libraries anyone can download

---

## Object-Oriented Programming

Instead of writing code as a step-by-step series of actions, you create objects with common components.

| Component | Details |
|---|---|
| Attributes | Properties or variables associated with an object |
| Methods | Functions or procedures that can be taken on the object; tied to the object instead of generally available |
| Instance | A copy of the object for each item (example: each product in a store) |

Example, a product object:

- Attributes: name, weight, price, description
- Methods: get price (returns the current price) and set price (changes the price to a value)
- Call methods on instances by name: get price on the bicycle returns $142; set price on the television with $800 changes its price

Exam: know what an object is, that its characteristics are stored in attributes, and that actions on objects are done with methods.
