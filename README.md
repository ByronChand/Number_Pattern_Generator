📘 Number Pattern

A simple Python project that generates a space-separated number pattern from 1 up to n.
This project demonstrates beginner-friendly Python concepts including loops, input validation, and string construction.

📌 Objective

The goal of this program is to:

Define a function named number_pattern that accepts one parameter n.

Return a string containing the integers from 1 to n separated by spaces.

Validate:

If n is not an integer, return:
Argument must be an integer value.

If n is less than 1, return:
Argument must be an integer greater than 0.

Use a for loop to construct the result.

🧠 How It Works

Both versions of the function:

Validate that the input is an integer.

Check that it is greater than 0.

Loop from 1 to n.

Build a clean, space-separated string of numbers.

🧩 Code Versions

This project includes two implementations of the same logic.

🔹 Version 1: String Concatenation
def number_pattern(n):
    # Check if n is an integer
    if not isinstance(n, int):
        return 'Argument must be an integer value.'
    
    # Check if n is positive
    if n < 1:
        return 'Argument must be an integer greater than 0.'
    
    # Build the pattern using a for loop
    result = ""
    for i in range(1, n + 1):
        result += str(i) + " "
    
    # Remove trailing space
    return result.strip()

🔹 Version 2: List Build + Join

A more efficient and more Pythonic approach:

def number_pattern(n):
    if not isinstance(n, int):
        return 'Argument must be an integer value.'
    if n < 1:
        return 'Argument must be an integer greater than 0.'
    parts = []
    for i in range(1, n + 1):
        parts.append(str(i))
    return " ".join(parts)

✅ Examples
number_pattern(4)
# "1 2 3 4"

number_pattern(1)
# "1"

number_pattern(0)
# "Argument must be an integer greater than 0."

number_pattern("hello")
# "Argument must be an integer value."

🚀 Features

Beginner-friendly and easy to understand

Demonstrates clean input validation

Shows two common approaches to building output strings

No external libraries required