# Python Calculator

A simple calculator that runs in the terminal. You choose an operation from a menu, enter the numbers, and get the answer.

## Features

- Basic math: add, subtract, multiply, divide, average
- Powers and roots: square, cube, square root, cube root, any root
- Percentage, factorial and logarithm
- Trigonometry: sin, cos, tan and their inverse
- Change radian to degree, and degree to radian

## Requirements

- Python 3.6 or newer
- No extra library is needed (it uses only the built-in `math` module)

## How to Run

1. Save the code in a file named `calculator.py`.
2. Open the terminal in the same folder.
3. Run this command:

```bash
python calculator.py
```

On some computers, use `python3` in place of `python`.

## Menu Options

| Number | Operation | Input needed |
|---|---|---|
| 1 | Addition | Two numbers |
| 2 | Subtraction | Two numbers |
| 3 | Multiplication | Two numbers |
| 4 | Division | Two numbers |
| 5 | Average | Two numbers |
| 6 | Root | First: which root. Second: the number |
| 7 | Square | One number |
| 8 | Cube | One number |
| 9 | Square root | One number |
| 10 | Cube root (rounded to a whole number) | One number |
| 11 | Percentage | First: total. Second: other number |
| 12 | Factorial | One whole number (0 or more) |
| 13 | sin | Angle in degrees |
| 14 | cos | Angle in degrees |
| 15 | tan | Angle in degrees |
| 16 | Inverse sin | Value from -1 to 1 |
| 17 | Inverse cos | Value from -1 to 1 |
| 18 | Inverse tan | One number |
| 19 | Logarithm | First: base. Second: number (whole numbers) |
| 20 | Radian to degree | Value in radians |
| 21 | Degree to radian | Value in degrees |
| 0 | Exit | None |

## Example

```text
Select an operator (0 to exit): 1
Enter first number: 10
Enter second number: 5
10.0 + 5.0 =  15.0
```

## Known Problems

- The program stops with an error if you type text in place of a number.
- It also stops if you divide by zero or enter a value that is not allowed.
- Cube root does not work for negative numbers.
- Square root of a negative number gives a complex number.
- Option 21 shows the word "radian" after your input, but your input is in degrees.
