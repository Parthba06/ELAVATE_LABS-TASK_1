# 🧮 Python Command-Line Calculator

This is a simple Python-based command-line calculator that performs four basic arithmetic operations: **Addition**, **Subtraction**, **Multiplication**, and **Division**. The calculator runs in a loop until the user chooses to exit.

---

## 🧠 What’s in the Code?

### 1. `add(x, y)`
- **Purpose**: Adds two numbers.
- **Returns**: `x + y`

### 2. `subtract(x, y)`
- **Purpose**: Subtracts the second number from the first.
- **Returns**: `x - y`

### 3. `multiply(x, y)`
- **Purpose**: Multiplies two numbers.
- **Returns**: `x * y`

### 4. `divide(x, y)`
- **Purpose**: Divides the first number by the second.
- **Returns**:
  - If `y == 0`: Returns error message `"Error! Division by zero."`
  - Else: Returns `x / y`

### 5. `calculator()`
- **Purpose**: Main function that displays a menu and handles user input.
- **Logic**:
  - Shows a menu with 5 options.
  - Takes user input for choice and numbers.
  - Calls the appropriate function based on choice.
  - Loops until the user selects "Exit".

---

## 🖥️ Sample Output

```text
Select operation:
1. Add
2. Subtract
3. Multiply
4. Divide
5. Exit
Enter choice (1/2/3/4/5): 1
Enter first number: 10
Enter second number: 5
10.0 + 5.0 = 15.0

Select operation:
1. Add
2. Subtract
3. Multiply
4. Divide
5. Exit
Enter choice (1/2/3/4/5): 4
Enter first number: 8
Enter second number: 0
8.0 / 0.0 = Error! Division by zero.

Select operation:
1. Add
2. Subtract
3. Multiply
4. Divide
5. Exit
Enter choice (1/2/3/4/5): 5
Exiting calculator. Goodbye!
