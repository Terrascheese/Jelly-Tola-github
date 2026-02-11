# Jelly Syntax Reference

## 1. Basic Syntax

### 1.1 Comments

Jelly supports single-line comments using the `#` symbol. Comments are ignored by the interpreter and are used to add explanatory notes to your code.

```jelly
# This is a single-line comment
print("Hello World!")  # This is also a comment
```

Comments are essential for making your code more readable and maintainable, especially for complex programs. They help explain the purpose of code sections, algorithms, or any non-obvious logic.

### 1.2 Variables

Variables in Jelly are used to store and manipulate data. Variable assignment is done using the `=` operator. Jelly is dynamically typed, meaning you don't need to specify the type of a variable when declaring it.

```jelly
name = "John"  # String variable
age = 25      # Integer variable
pi = 3.14     # Floating-point variable
is_student = True  # Boolean variable
```

Variable names can contain letters, numbers, and underscores, but they cannot start with a number. It's good practice to use descriptive variable names that reflect the purpose of the data they store.

### 1.3 Data Types

Jelly supports several fundamental data types that are used to represent different kinds of values:

| Type | Example | Description |
|------|---------|-------------|
| Number | `42, 3.14` | Represents integers and floating-point numbers |
| String | `"Hello"` | Represents text enclosed in double quotes |
| Boolean | `True, False` | Represents logical true or false values |
| List | `[1, 2, 3]` | Represents an ordered collection of values |
| Dictionary | `{"name": "John", "age": 25}` | Represents a collection of key-value pairs |
| None | `None` | Represents the absence of a value |

#### Numbers

Numbers in Jelly can be integers (whole numbers) or floating-point numbers (numbers with decimal points). Jelly automatically handles conversions between these types in appropriate contexts.

```jelly
# Integer examples
count = 10
negative = -5

# Floating-point examples
temperature = 98.6
scientific = 6.022e23  # Scientific notation
```

#### Strings

Strings in Jelly are sequences of characters enclosed in double quotes (`"`). You can include special characters using escape sequences, such as `\n` for a newline or `\t` for a tab.

```jelly
# String examples
message = "Hello, World!"
multiline = "Line 1\nLine 2"  # String with newline
escaped = "He said, \"Hello!\""  # String with escaped quotes
```

#### Booleans

Boolean values represent logical states and can be either `True` or `False`. They are commonly used in conditional statements and loops.

```jelly
# Boolean examples
is_valid = True
has_permission = False
```

#### Lists

Lists are ordered collections of values that can contain elements of different types. Lists are enclosed in square brackets (`[]`), and elements are separated by commas.

```jelly
# List examples
numbers = [1, 2, 3, 4, 5]
mixed = ["apple", 42, True, 3.14]  # List with mixed types
empty = []  # Empty list
```

#### Dictionaries

Dictionaries are unordered collections of key-value pairs. They are enclosed in curly braces (`{}`), and each key-value pair is written as `key: value`.

```jelly
# Dictionary examples
person = {"name": "John", "age": 25, "city": "New York"}
empty_dict = {}  # Empty dictionary
```

#### None

The `None` value represents the absence of a value or a null value. It is often used as a default value or to indicate that a variable has not been assigned a meaningful value.

```jelly
# None examples
result = None
optional_value = None
```

### 1.4 Operators

Jelly supports various operators for performing operations on values. These operators can be categorized into different types based on their functionality.

#### Arithmetic Operators

Arithmetic operators are used to perform mathematical calculations:

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Subtraction | `5 - 3` | `2` |
| `*` | Multiplication | `5 * 3` | `15` |
| `/` | Division | `6 / 3` | `2.0` |
| `%` | Modulo (remainder) | `7 % 3` | `1` |

The `+` operator can also be used for string concatenation:

```jelly
first_name = "John"
last_name = "Doe"
full_name = first_name + " " + last_name  # Results in "John Doe"
```

#### Comparison Operators

Comparison operators are used to compare values and return boolean results:

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `==` | Equal to | `5 == 5` | `True` |
| `!=` | Not equal to | `5 != 3` | `True` |
| `<` | Less than | `3 < 5` | `True` |
| `>` | Greater than | `5 > 3` | `True` |
| `<=` | Less than or equal to | `3 <= 5` | `True` |
| `>=` | Greater than or equal to | `5 >= 3` | `True` |

#### Logical Operators

Logical operators are used to combine boolean values and return boolean results:

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `and` | Logical AND | `True and False` | `False` |
| `or` | Logical OR | `True or False` | `True` |
| `not` | Logical NOT | `not True` | `False` |

## 2. Control Flow

Control flow statements allow you to control the order in which code is executed based on conditions and loops.

### 2.1 Conditional Statements

Conditional statements execute different blocks of code based on whether certain conditions are true or false.

#### if Statement

The `if` statement executes a block of code if a condition is true:

```jelly
age = 18

if age >= 18:
    print("You are an adult")
```

#### if-else Statement

The `if-else` statement executes one block of code if a condition is true and another block if the condition is false:

```jelly
age = 16

if age >= 18:
    print("You are an adult")
else:
    print("You are not an adult")
```

#### if-elif-else Statement

The `if-elif-else` statement allows you to check multiple conditions in sequence:

```jelly
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")
elif score >= 70:
    print("Grade: C")
elif score >= 60:
    print("Grade: D")
else:
    print("Grade: F")
```

### 2.2 Loop Statements

Loop statements allow you to execute a block of code repeatedly.

#### while Loop

The `while` loop executes a block of code as long as a condition remains true:

```jelly
count = 0

while count < 5:
    print("Count: " + count)
    count = count + 1
```

It's important to ensure that the condition in a `while` loop will eventually become false to avoid infinite loops.

#### for Loop

The `for` loop iterates over items in a collection, such as a list:

```jelly
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print("Fruit: " + fruit)
```

You can also use the `for` loop to iterate over a range of numbers by creating a list of numbers:

```jelly
# Create a list of numbers from 1 to 5
numbers = [1, 2, 3, 4, 5]

for number in numbers:
    print("Number: " + number)
```

### 2.3 Loop Control

Jelly provides statements to control the execution of loops:

#### break Statement

The `break` statement exits a loop immediately:

```jelly
for number in [1, 2, 3, 4, 5]:
    if number == 3:
        break  # Exit the loop when number is 3
    print("Number: " + number)  # Prints 1 and 2
```

#### continue Statement

The `continue` statement skips the rest of the current iteration and moves to the next one:

```jelly
for number in [1, 2, 3, 4, 5]:
    if number == 3:
        continue  # Skip the rest of the loop body for number 3
    print("Number: " + number)  # Prints 1, 2, 4, and 5
```

## 3. Functions

Functions are reusable blocks of code that perform a specific task. They allow you to organize your code into logical units and avoid repetition.

### 3.1 Function Definition

To define a function in Jelly, use the `def` keyword followed by the function name, parameters in parentheses, and a colon. The function body is indented below the definition.

```jelly
def greet(name):
    print("Hello, " + name + "!")

# Call the function
greet("John")  # Output: Hello, John!
```

Functions can take multiple parameters:

```jelly
def add(a, b):
    return a + b

# Call the function
result = add(5, 3)
print("5 + 3 = " + result)  # Output: 5 + 3 = 8
```

### 3.2 Return Values

Functions can return values using the `return` statement. The return value can be used in expressions or assigned to variables:

```jelly
def calculate_area(radius):
    if radius < 0:
        return None  # Return None for invalid input
    return 3.14 * radius * radius

# Call the function
area = calculate_area(5)
if area is not None:
    print("Area: " + area)  # Output: Area: 78.5
```

If a function doesn't explicitly return a value, it implicitly returns `None`.

### 3.3 Function Scope

Variables defined inside a function have local scope, meaning they are only accessible within that function. Variables defined outside of functions have global scope and can be accessed from anywhere in the program:

```jelly
# Global variable
global_var = "I'm global"

def my_function():
    # Local variable
    local_var = "I'm local"
    print(global_var)  # Can access global variable
    print(local_var)   # Can access local variable

my_function()
print(global_var)  # Can access global variable
# print(local_var)  # Would cause an error - local_var is not defined in global scope
```

## 4. Input and Output

### 4.1 Output

The `print()` function is used to display output to the console:

```jelly
print("Hello World!")  # Print a string
print(42)            # Print a number
print(3.14)          # Print a floating-point number
print(True)          # Print a boolean
print([1, 2, 3])     # Print a list
print({"name": "John"})  # Print a dictionary
```

You can also print multiple values in a single `print()` call by concatenating them:

```jelly
name = "John"
age = 25
print("Name: " + name + ", Age: " + age)
```

### 4.2 Input

The `input()` function is used to get input from the user. It can take an optional prompt string:

```jelly
# Get input without a prompt
name = input()

# Get input with a prompt
age = input("Enter your age: ")

print("Hello, " + name + "! You are " + age + " years old.")
```

The `input()` function always returns a string, even if the user enters a number. If you need to use the input as a number, you may need to convert it:

```jelly
# Get input and convert to integer
age_str = input("Enter your age: ")
age = int(age_str)  # Convert string to integer

if age >= 18:
    print("You are an adult")
else:
    print("You are not an adult")
```

## 5. Data Structures

### 5.1 Lists

Lists are ordered collections of values that can be modified (mutable). They are one of the most commonly used data structures in Jelly.

#### Creating Lists

```jelly
# Create an empty list
empty_list = []

# Create a list with initial values
numbers = [1, 2, 3, 4, 5]
fruits = ["apple", "banana", "cherry"]
mixed = ["apple", 42, True, 3.14]
```

#### Accessing List Elements

List elements are accessed using zero-based indexing:

```jelly
fruits = ["apple", "banana", "cherry"]

print(fruits[0])  # Access first element: "apple"
print(fruits[1])  # Access second element: "banana"
print(fruits[2])  # Access third element: "cherry"
```

#### Modifying Lists

You can modify list elements by assigning new values to specific indices:

```jelly
fruits = ["apple", "banana", "cherry"]
fruits[1] = "orange"  # Change second element to "orange"
print(fruits)  # Output: ["apple", "orange", "cherry"]
```

### 5.2 Dictionaries

Dictionaries are unordered collections of key-value pairs. They are useful for storing data that can be accessed by a unique key.

#### Creating Dictionaries

```jelly
# Create an empty dictionary
empty_dict = {}

# Create a dictionary with initial values
person = {"name": "John", "age": 25, "city": "New York"}
```

#### Accessing Dictionary Elements

Dictionary values are accessed using their keys:

```jelly
person = {"name": "John", "age": 25, "city": "New York"}

print(person["name"])  # Access value by key: "John"
print(person["age"])   # Access value by key: 25
print(person["city"])  # Access value by key: "New York"
```

#### Modifying Dictionaries

You can add new key-value pairs or modify existing ones:

```jelly
person = {"name": "John", "age": 25}

# Add a new key-value pair
person["city"] = "New York"

# Modify an existing value
person["age"] = 26

print(person)  # Output: {"name": "John", "age": 26, "city": "New York"}
```

## 6. Module Import

Modules are files containing code that can be reused in other programs. Jelly supports importing both built-in modules and custom modules.

### 6.1 Importing Modules

To import a module, use the `import` keyword followed by the module name:

```jelly
# Import the math module
import math

# Use functions from the math module
print("PI = " + math.PI)
print("5 + 3 = " + math.add(5, 3))
```

### 6.2 Importing with Aliases

You can import a module with an alias to make it easier to reference:

```jelly
# Import the math module with an alias
import math as m

# Use the alias to access module functions
print("PI = " + m.PI)
print("5 + 3 = " + m.add(5, 3))
```

## 7. System Commands

Jelly provides the `system()` function to interact with the operating system:

```jelly
# Execute a system command
system(run, "echo Hello System!")

# Get current working directory
print(system(cwd))

# Change directory
system(chdir, "C:\\Users")

# Get an environment variable
print(system(getenv, "PATH"))

# Set an environment variable
system(setenv, "MY_VAR", "my_value")
```

The `system()` function takes different command types as its first argument, followed by any necessary parameters:

| Command Type | Description | Parameters |
|--------------|-------------|------------|
| `run` | Execute a system command | Command string |
| `getenv` | Get an environment variable | Variable name |
| `setenv` | Set an environment variable | Variable name, value |
| `cwd` | Get current working directory | None |
| `chdir` | Change directory | Path |

## 8. File Operations

### 8.1 Opening Files

The `open()` function is used to open files for reading or writing:

```jelly
# Open a file for reading
file = open("example.txt", "r")

# Open a file for writing (creates file if it doesn't exist)
file = open("output.txt", "w")

# Open a file for appending
file = open("log.txt", "a")
```

The second argument to `open()` specifies the mode:

| Mode | Description |
|------|-------------|
| `r` | Read mode (default) |
| `w` | Write mode (overwrites existing file) |
| `a` | Append mode (adds to end of file) |
| `r+` | Read and write mode |

### 8.2 Reading Files

Once a file is opened for reading, you can read its contents:

```jelly
# Open file for reading
with open("example.txt", "r") as file:
    # Read entire file
    content = file.read()
    print(content)
```

The `with` statement is recommended when working with files because it automatically closes the file when the block is exited, even if an error occurs.

### 8.3 Writing Files

To write to a file, open it in write or append mode:

```jelly
# Open file for writing
with open("output.txt", "w") as file:
    file.write("Hello World!\n")
    file.write("This is a test.\n")
```

### 8.4 Closing Files

It's important to close files when you're done with them to free up system resources. The `with` statement automatically handles this, but if you don't use `with`, you should close the file explicitly:

```jelly
# Open file
file = open("example.txt", "r")

# Read content
content = file.read()
print(content)

# Close file
file.close()
```

## 9. Error Handling

Jelly includes a comprehensive error handling system that helps you identify and fix issues in your code.

### 9.1 Common Error Types

| Error Type | Description | Example |
|------------|-------------|---------|
| SyntaxError | Invalid syntax | `print("Hello"` (missing closing parenthesis) |
| NameError | Undefined variable | `print(undefined_var)` |
| TypeError | Invalid operation for a type | `"5" + 3` (cannot add string and number) |
| ZeroDivisionError | Division by zero | `5 / 0` |
| IndexError | Invalid list index | `[1, 2, 3][5]` (index out of range) |
| KeyError | Invalid dictionary key | `{"name": "John"}["age"]` (key not found) |

### 9.2 Error Messages

When an error occurs, Jelly provides an error message that includes information about the type of error and where it occurred:

```
Error: Name 'undefined_var' is not defined
Line: 1, Column: 6
```

This information can help you quickly identify and fix issues in your code.

### 9.3 Handling Errors

While Jelly automatically reports errors, you can also handle them gracefully in your code using try-except blocks:

```jelly
try:
    # Code that might cause an error
    result = 10 / 0
except ZeroDivisionError:
    # Code to handle the error
    print("Cannot divide by zero!")
    result = 0

print("Result: " + result)
```

This allows your program to continue running even if an error occurs, rather than crashing.

## 10. Best Practices

### 10.1 Code Style

- Use descriptive variable and function names
- Indent code consistently (4 spaces is recommended)
- Use comments to explain complex code
- Break long lines of code for readability
- Group related code into functions

### 10.2 Performance Tips

- Avoid unnecessary calculations
- Use appropriate data structures for your needs
- Close files when you're done with them
- Avoid infinite loops
- Use functions to avoid code repetition

### 10.3 Debugging Tips

- Use `print()` statements to track variable values
- Test small parts of your code individually
- Use the REPL for quick testing
- Read error messages carefully
- Break down complex problems into smaller parts

## 11. Conclusion

This syntax reference provides a comprehensive overview of the Jelly programming language. By understanding these concepts and syntax rules, you'll be able to write effective Jelly programs for a variety of tasks.

Remember that practice is key to mastering any programming language. Try experimenting with the examples provided, and don't be afraid to explore and create your own programs. As you gain experience, you'll find that Jelly's simplicity and flexibility make it a powerful tool for both learning programming and solving real-world problems.
