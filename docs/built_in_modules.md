# Jelly Built-in Modules

## 1. Math Module

### 1.1 Module Introduction

The `math` module provides a comprehensive set of mathematical functions and constants for performing various mathematical calculations. It is designed to support both basic arithmetic operations and more advanced mathematical functions, making it a valuable tool for any program that requires mathematical computations.

### 1.2 Constants

The `math` module includes several important mathematical constants:

| Constant | Value | Description |
|----------|-------|-------------|
| `math.PI` | 3.141592653589793 | The mathematical constant π (pi), representing the ratio of a circle's circumference to its diameter |
| `math.E` | 2.718281828459045 | The mathematical constant e, the base of natural logarithms |
| `math.VERSION` | "1.0.0 (built-in)" | The version of the math module |

These constants provide convenient access to commonly used mathematical values with high precision.

### 1.3 Functions

#### Basic Arithmetic Operations

The `math` module includes functions for basic arithmetic operations:

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `math.add(a, b)` | `a`: First number<br>`b`: Second number | The sum of `a` and `b` | Addition operation |
| `math.subtract(a, b)` | `a`: First number<br>`b`: Second number | The difference between `a` and `b` | Subtraction operation |
| `math.multiply(a, b)` | `a`: First number<br>`b`: Second number | The product of `a` and `b` | Multiplication operation |
| `math.divide(a, b)` | `a`: Dividend<br>`b`: Divisor | The quotient of `a` divided by `b` | Division operation (returns infinity if `b` is 0) |
| `math.mod(a, b)` | `a`: Dividend<br>`b`: Divisor | The remainder when `a` is divided by `b` | Modulo operation (returns NaN if `b` is 0) |

#### Advanced Mathematical Functions

For more complex calculations, the `math` module provides a range of advanced functions:

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `math.square(x)` | `x`: Number to square | The square of `x` | Computes `x * x` |
| `math.sqrt(x)` | `x`: Number to compute square root for | The square root of `x` | Returns the principal square root (returns NaN for negative `x`) |
| `math.power(x, y)` | `x`: Base<br>`y`: Exponent | `x` raised to the power of `y` | Computes `x ** y` |
| `math.abs(x)` | `x`: Number to compute absolute value for | The absolute value of `x` | Returns the non-negative value of `x` |
| `math.max(a, b)` | `a`: First number<br>`b`: Second number | The larger of the two numbers | Returns the maximum value |
| `math.min(a, b)` | `a`: First number<br>`b`: Second number | The smaller of the two numbers | Returns the minimum value |

#### Number Property Functions

These functions help determine properties of numbers:

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `math.is_even(x)` | `x`: Integer to check | Boolean | Returns `True` if `x` is even, `False` otherwise |
| `math.is_odd(x)` | `x`: Integer to check | Boolean | Returns `True` if `x` is odd, `False` otherwise |
| `math.is_positive(x)` | `x`: Number to check | Boolean | Returns `True` if `x` is positive, `False` otherwise |
| `math.is_negative(x)` | `x`: Number to check | Boolean | Returns `True` if `x` is negative, `False` otherwise |

#### Rounding Functions

The `math` module includes functions for rounding numbers:

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `math.floor(x)` | `x`: Number to round down | Integer | Returns the largest integer less than or equal to `x` |
| `math.ceil(x)` | `x`: Number to round up | Integer | Returns the smallest integer greater than or equal to `x` |
| `math.round(x)` | `x`: Number to round | Integer | Returns `x` rounded to the nearest integer |
| `math.factorial(n)` | `n`: Non-negative integer | Integer | Returns the factorial of `n` (n!) |

### 1.4 Usage Examples

Here are some examples of how to use the `math` module in your Jelly programs:

#### Basic Arithmetic

```jelly
import math

# Basic addition
result = math.add(5, 3)
print("5 + 3 = " + result)  # Output: 5 + 3 = 8

# Subtraction
result = math.subtract(10, 4)
print("10 - 4 = " + result)  # Output: 10 - 4 = 6

# Multiplication
result = math.multiply(6, 7)
print("6 * 7 = " + result)  # Output: 6 * 7 = 42

# Division
result = math.divide(20, 4)
print("20 / 4 = " + result)  # Output: 20 / 4 = 5.0

# Modulo
result = math.mod(15, 4)
print("15 % 4 = " + result)  # Output: 15 % 4 = 3
```

#### Advanced Functions

```jelly
import math

# Square
result = math.square(9)
print("9 squared = " + result)  # Output: 9 squared = 81

# Square root
result = math.sqrt(64)
print("Square root of 64 = " + result)  # Output: Square root of 64 = 8.0

# Power
result = math.power(2, 10)
print("2^10 = " + result)  # Output: 2^10 = 1024

# Absolute value
result = math.abs(-15)
print("Absolute value of -15 = " + result)  # Output: Absolute value of -15 = 15

# Maximum and minimum
max_val = math.max(10, 20)
min_val = math.min(10, 20)
print("Max of 10 and 20 = " + max_val)  # Output: Max of 10 and 20 = 20
print("Min of 10 and 20 = " + min_val)  # Output: Min of 10 and 20 = 10
```

#### Number Properties

```jelly
import math

# Check if numbers are even or odd
print("Is 4 even? " + math.is_even(4))  # Output: Is 4 even? True
print("Is 7 odd? " + math.is_odd(7))  # Output: Is 7 odd? True

# Check if numbers are positive or negative
print("Is 10 positive? " + math.is_positive(10))  # Output: Is 10 positive? True
print("Is -5 negative? " + math.is_negative(-5))  # Output: Is -5 negative? True
```

#### Rounding

```jelly
import math

# Floor
result = math.floor(3.7)
print("Floor of 3.7 = " + result)  # Output: Floor of 3.7 = 3

# Ceiling
result = math.ceil(3.2)
print("Ceiling of 3.2 = " + result)  # Output: Ceiling of 3.2 = 4

# Round
result = math.round(3.6)
print("Round of 3.6 = " + result)  # Output: Round of 3.6 = 4

# Factorial
result = math.factorial(5)
print("Factorial of 5 = " + result)  # Output: Factorial of 5 = 120
```

#### Using Constants

```jelly
import math

# Use PI constant
radius = 5
circumference = 2 * math.PI * radius
print("Circumference of circle with radius 5: " + circumference)

# Use E constant
exponential = math.power(math.E, 1)
print("e^1 = " + exponential)

# Print module version
print("Math module version: " + math.VERSION)
```

## 2. Time Module

### 2.1 Module Introduction

The `time` module provides a set of functions for working with time-related operations. It allows you to get the current time, introduce delays in your program, and format time values in various ways. This module is particularly useful for programs that need to measure time intervals, schedule events, or display time information.

### 2.2 Constants

The `time` module includes several constants related to time measurements:

| Constant | Value | Description |
|----------|-------|-------------|
| `time.SECONDS_PER_MINUTE` | 60 | Number of seconds in a minute |
| `time.SECONDS_PER_HOUR` | 3600 | Number of seconds in an hour |
| `time.SECONDS_PER_DAY` | 86400 | Number of seconds in a day |

These constants provide convenient references for common time conversions.

### 2.3 Functions

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `time.time()` | None | Float | Returns the current time as a timestamp (seconds since the epoch) |
| `time.sleep(x)` | `x`: Number of seconds to sleep | None | Suspends execution for the specified number of seconds |
| `time.ctime()` | None | String | Returns a string representation of the current local time |

### 2.4 Usage Examples

#### Getting Current Time

```jelly
import time

# Get current timestamp
timestamp = time.time()
print("Current timestamp: " + timestamp)

# Get current time as string
time_string = time.ctime()
print("Current time: " + time_string)
```

#### Adding Delays

```jelly
import time

print("Starting countdown...")

# Countdown with 1-second delays
for i in range(5, 0, -1):
    print(i)
    time.sleep(1)

print("Blast off!")
```

#### Using Time Constants

```jelly
import time

# Convert minutes to seconds
minutes = 2
seconds = minutes * time.SECONDS_PER_MINUTE
print(minutes + " minutes = " + seconds + " seconds")

# Convert hours to seconds
hours = 3
seconds = hours * time.SECONDS_PER_HOUR
print(hours + " hours = " + seconds + " seconds")

# Convert days to seconds
days = 1
seconds = days * time.SECONDS_PER_DAY
print(days + " day = " + seconds + " seconds")
```

#### Measuring Execution Time

```jelly
import time

# Record start time
start_time = time.time()

# Perform some operation
result = 0
for i in range(1000000):
    result += i

# Record end time
end_time = time.time()

# Calculate elapsed time
elapsed = end_time - start_time
print("Operation took " + elapsed + " seconds")
```

## 3. Random Module

### 3.1 Module Introduction

The `random` module provides functions for generating random numbers and making random selections. It is essential for programs that need to introduce randomness, such as games, simulations, or randomized algorithms. The module uses a pseudorandom number generator, which means the sequence of numbers appears random but is actually determined by an initial seed value.

### 3.2 Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `random.RAND_MAX` | 1.0 | The maximum value returned by `random()` |

### 3.3 Functions

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `random.random()` | None | Float | Returns a random float in the range [0.0, 1.0) |
| `random.randint(a, b)` | `a`: Minimum value<br>`b`: Maximum value | Integer | Returns a random integer in the range [a, b] |
| `random.uniform(a, b)` | `a`: Minimum value<br>`b`: Maximum value | Float | Returns a random float in the range [a, b] |
| `random.choice(lst)` | `lst`: List of values | Any type | Returns a randomly selected element from the list |
| `random.shuffle(lst)` | `lst`: List to shuffle | None | Shuffles the elements of the list in place |

### 3.4 Usage Examples

#### Generating Random Numbers

```jelly
import random

# Generate random float between 0 and 1
random_float = random.random()
print("Random float: " + random_float)

# Generate random integer between 1 and 10
random_int = random.randint(1, 10)
print("Random integer (1-10): " + random_int)

# Generate random float between 1 and 10
random_uniform = random.uniform(1, 10)
print("Random float (1-10): " + random_uniform)

# Print maximum random value constant
print("Maximum random value: " + random.RAND_MAX)
```

#### Random Selection

```jelly
import random

# Randomly select from a list
fruits = ["apple", "banana", "cherry", "date", "elderberry"]
selected_fruit = random.choice(fruits)
print("Randomly selected fruit: " + selected_fruit)

# Shuffle a list
cards = ["Ace", "King", "Queen", "Jack", "10", "9"]
print("Original deck: " + cards)
random.shuffle(cards)
print("Shuffled deck: " + cards)
```

#### Using Random Numbers in Games

```jelly
import random

# Simulate rolling a six-sided die
print("Rolling a die...")
die_roll = random.randint(1, 6)
print("You rolled a " + die_roll)

# Simulate flipping a coin
print("Flipping a coin...")
coin_flip = random.choice(["Heads", "Tails"])
print("The coin landed on " + coin_flip)

# Generate a random password
print("Generating random password...")
characters = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*"
password = ""
for i in range(10):
    password += random.choice(characters)
print("Your random password: " + password)
```

## 4. OS Module

### 4.1 Module Introduction

The `os` module provides a wide range of functions for interacting with the operating system. It allows you to perform file system operations, access environment variables, get process information, and execute system commands. This module is essential for programs that need to interact with the underlying operating system, such as file managers, system utilities, or installation scripts.

### 4.2 Functions

#### File System Operations

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `os.getcwd()` | None | String | Returns the current working directory |
| `os.chdir(path)` | `path`: New working directory | None | Changes the current working directory to the specified path |
| `os.listdir(path)` | `path`: Directory to list (optional) | List | Returns a list of files and directories in the specified path |
| `os.mkdir(path)` | `path`: Directory to create | None | Creates a new directory |
| `os.rmdir(path)` | `path`: Directory to remove | None | Removes an empty directory |
| `os.remove(path)` | `path`: File to remove | None | Removes a file |
| `os.rename(src, dst)` | `src`: Source path<br>`dst`: Destination path | None | Renames a file or directory |
| `os.path_exists(path)` | `path`: Path to check | Boolean | Returns `True` if the path exists, `False` otherwise |
| `os.is_dir(path)` | `path`: Path to check | Boolean | Returns `True` if the path is a directory, `False` otherwise |
| `os.is_file(path)` | `path`: Path to check | Boolean | Returns `True` if the path is a file, `False` otherwise |
| `os.file_size(path)` | `path`: File path | Integer | Returns the size of the file in bytes |
| `os.basename(path)` | `path`: Path | String | Returns the filename portion of the path |
| `os.dirname(path)` | `path`: Path | String | Returns the directory portion of the path |
| `os.join(*args)` | `*args`: Path components | String | Joins multiple path components into a single path |

#### Process Operations

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `os.getpid()` | None | Integer | Returns the process ID of the current process |
| `os.system(cmd)` | `cmd`: Command to execute | Integer | Executes the specified command in a subshell |

#### Environment Variables

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `os.environ()` | None | Dictionary | Returns a dictionary of environment variables |
| `os.getenv(name, default)` | `name`: Environment variable name<br>`default`: Default value (optional) | String | Returns the value of the environment variable, or the default if it doesn't exist |
| `os.setenv(name, value)` | `name`: Environment variable name<br>`value`: New value | None | Sets the value of an environment variable |

#### System Information

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `os.name` | None | String | Returns the operating system name |
| `os.uname()` | None | Object | Returns system information (not available on all platforms) |
| `os.platform()` | None | String | Returns a string identifying the platform |

### 4.3 Constants

| Constant | Description |
|----------|-------------|
| `os.sep` | Path separator ("\\" on Windows, "/" on Unix-like systems) |
| `os.pathsep` | Path list separator (":" on Unix-like systems, ";" on Windows) |
| `os.linesep` | Line separator ("\n" on Unix-like systems, "\r\n" on Windows) |

### 4.4 Usage Examples

#### File System Operations

```jelly
import os

# Get current working directory
cwd = os.getcwd()
print("Current working directory: " + cwd)

# List contents of current directory
print("Contents of current directory:")
files = os.listdir()
for file in files:
    print("  " + file)

# Create a new directory
new_dir = "test_directory"
os.mkdir(new_dir)
print("Created directory: " + new_dir)

# Check if path exists
if os.path_exists(new_dir):
    print("Directory exists: " + new_dir)

# Check if path is a directory
if os.is_dir(new_dir):
    print(new_dir + " is a directory")

# Remove the directory
os.rmdir(new_dir)
print("Removed directory: " + new_dir)
```

#### File Operations

```jelly
import os

# Create a test file
with open("test.txt", "w") as f:
    f.write("Hello, World!")

# Check if file exists
if os.path_exists("test.txt"):
    print("File exists: test.txt")

# Check if path is a file
if os.is_file("test.txt"):
    print("test.txt is a file")

# Get file size
file_size = os.file_size("test.txt")
print("File size: " + file_size + " bytes")

# Rename the file
os.rename("test.txt", "renamed.txt")
print("Renamed file to: renamed.txt")

# Get filename from path
filename = os.basename("C:\\Users\\John\\Documents\\file.txt")
print("Filename: " + filename)

# Get directory from path
dirname = os.dirname("C:\\Users\\John\\Documents\\file.txt")
print("Directory: " + dirname)

# Join path components
joined_path = os.join("C:\\Users", "John", "Documents")
print("Joined path: " + joined_path)

# Remove the file
os.remove("renamed.txt")
print("Removed file: renamed.txt")
```

#### Process Information

```jelly
import os

# Get current process ID
pid = os.getpid()
print("Current process ID: " + pid)

# Execute a system command
print("Executing system command...")
os.system("echo Hello from system command")
```

#### Environment Variables

```jelly
import os

# Get all environment variables
env_vars = os.environ()
print("Environment variables:")
for key, value in env_vars.items():
    print("  " + key + "=" + value)

# Get specific environment variable
path = os.getenv("PATH")
print("PATH environment variable:")
print(path)

# Get environment variable with default
nonexistent = os.getenv("NONEXISTENT_VAR", "Default value")
print("NONEXISTENT_VAR: " + nonexistent)

# Set environment variable
os.setenv("MY_VAR", "my_value")
print("Set MY_VAR to: my_value")

# Verify the variable was set
my_var = os.getenv("MY_VAR")
print("MY_VAR now has value: " + my_var)
```

#### System Information

```jelly
import os

# Get operating system name
os_name = os.name
print("Operating system name: " + os_name)

# Get platform information
platform = os.platform()
print("Platform: " + platform)

# Print path separator
print("Path separator: " + os.sep)

# Print path list separator
print("Path list separator: " + os.pathsep)

# Print line separator
print("Line separator: " + os.linesep)
```

## 5. Jkinter Module

### 5.1 Module Introduction

The `Jkinter` module provides a simple graphical user interface (GUI) library for Jelly. It is built on top of Python's Tkinter library and offers a simplified interface for creating basic GUI applications. With Jkinter, you can create windows, add labels and buttons, and handle user interactions, making it possible to build simple desktop applications with Jelly.

### 5.2 Functions

| Function | Parameters | Return Value | Description |
|----------|------------|-------------|-------------|
| `Jkinter.create_window(title, width, height, window_icon_path, taskbar_icon_path)` | `title`: Window title<br>`width`: Window width in pixels<br>`height`: Window height in pixels<br>`window_icon_path`: Path to window icon (optional)<br>`taskbar_icon_path`: Path to taskbar icon (optional) | Integer | Creates a new window and returns a window ID |
| `Jkinter.add_label(window_id, text, x, y)` | `window_id`: ID of window to add label to<br>`text`: Label text<br>`x`: X coordinate<br>`y`: Y coordinate | Integer | Adds a label to the specified window |
| `Jkinter.add_button(window_id, text, x, y, command)` | `window_id`: ID of window to add button to<br>`text`: Button text<br>`x`: X coordinate<br>`y`: Y coordinate<br>`command`: Function to execute when button is clicked | Integer | Adds a button to the specified window |
| `Jkinter.show_window(window_id)` | `window_id`: ID of window to show | Boolean | Shows the specified window |
| `Jkinter.mainloop()` | None | None | Starts the GUI event loop |
| `Jkinter.set_title(window_id, title)` | `window_id`: ID of window to modify<br>`title`: New window title | Boolean | Sets the title of the specified window |

### 5.3 Usage Examples

#### Creating a Simple Window

```jelly
import Jkinter

# Create a window
window_id = Jkinter.create_window("My First GUI", 400, 300)

# Show the window
Jkinter.show_window(window_id)

# Start the event loop
Jkinter.mainloop()
```

#### Adding Labels and Buttons

```jelly
import Jkinter

# Create a window
window_id = Jkinter.create_window("Interactive GUI", 400, 300)

# Add a label
Jkinter.add_label(window_id, "Welcome to Jelly GUI!", 150, 50)

# Define a function to handle button click
def on_button_click():
    print("Button clicked!")

# Add a button
Jkinter.add_button(window_id, "Click Me!", 150, 100, on_button_click)

# Show the window
Jkinter.show_window(window_id)

# Start the event loop
Jkinter.mainloop()
```

#### Updating Window Title

```jelly
import Jkinter

# Create a window
window_id = Jkinter.create_window("Old Title", 400, 300)

# Change the window title
Jkinter.set_title(window_id, "New Title")

# Add a label
Jkinter.add_label(window_id, "Window title has been changed!", 100, 100)

# Show the window
Jkinter.show_window(window_id)

# Start the event loop
Jkinter.mainloop()
```

#### Creating Multiple Windows

```jelly
import Jkinter

# Create first window
window1 = Jkinter.create_window("Window 1", 300, 200)
Jkinter.add_label(window1, "This is Window 1", 100, 50)

# Create second window
window2 = Jkinter.create_window("Window 2", 300, 200)
Jkinter.add_label(window2, "This is Window 2", 100, 50)

# Show both windows
Jkinter.show_window(window1)
Jkinter.show_window(window2)

# Start the event loop
Jkinter.mainloop()
```

#### Using Icons

```jelly
import Jkinter

# Create a window with icons
# Note: Replace with actual icon paths
window_id = Jkinter.create_window(
    "Window with Icons", 
    400, 
    300,
    window_icon_path="path/to/window_icon.ico",
    taskbar_icon_path="path/to/taskbar_icon.ico"
)

# Add a label
Jkinter.add_label(window_id, "Window with custom icons", 120, 100)

# Show the window
Jkinter.show_window(window_id)

# Start the event loop
Jkinter.mainloop()
```

## 6. Conclusion

Jelly's built-in modules provide a rich set of functionality that extends the core capabilities of the language. From mathematical calculations to GUI creation, these modules enable you to build a wide variety of applications without having to implement everything from scratch.

By understanding and utilizing these modules effectively, you can:

1. **Solve complex problems more efficiently** - Use specialized functions for tasks like mathematical calculations, random number generation, and time operations

2. **Interact with the system** - Access file systems, environment variables, and execute system commands

3. **Create user-friendly interfaces** - Build simple GUI applications with buttons, labels, and windows

4. **Write more maintainable code** - Organize your code into logical modules and reuse functionality

As you develop more complex Jelly programs, you'll find these built-in modules to be invaluable tools that save time and effort while enabling more sophisticated functionality.

Remember that you can also create your own custom modules to extend Jelly even further, allowing you to tailor the language to your specific needs and share reusable code across multiple projects.
