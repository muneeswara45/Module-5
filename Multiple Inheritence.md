# Arithmetic Operations Using Multiple Inheritance in Python

## 🎯 Aim

To write a Python program to perform basic arithmetic operations such as **Addition, Subtraction, and Division** using **Multiple Inheritance**.

## 📘 Description

- **Class 1: `Calculation1`**
  - Defines the `Summation(a, b)` method to calculate the sum of two numbers.

- **Class 2: `Calculation2`**
  - Defines the `Subtraction(a, b)` method to calculate the difference between two numbers.

- **Derived Class: `Derived`**
  - Inherits from both `Calculation1` and `Calculation2`.
  - Defines the `Division(a, b)` method to calculate the division of two numbers.

## 🧠 Algorithm

1. Start the program.
2. Define a class named `Calculation1`.
3. Create the `Summation(a, b)` method to return the sum of two numbers.
4. Define another class named `Calculation2`.
5. Create the `Subtraction(a, b)` method to return the difference between two numbers.
6. Define a class named `Derived` that inherits from both `Calculation1` and `Calculation2`.
7. Create the `Division(a, b)` method to return the division result.
8. Get two numbers from the user.
9. Create an object of the `Derived` class.
10. Call all three methods and display their results.
11. Stop the program.

## 💻 Program

```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

obj = Derived()

print("Addition:", obj.Summation(a, b))
print("Subtraction:", obj.Subtraction(a, b))

if b != 0:
    print("Division:", obj.Division(a, b))
else:
    print("Division is not possible because the second number is zero.")
```

## 📤 Output Example

```text
Enter first number: 20
Enter second number: 10
Addition: 30.0
Subtraction: 10.0
Division: 2.0
```

## ✅ Result

Thus, the Python program successfully demonstrates **Multiple Inheritance** by inheriting methods from `Calculation1` and `Calculation2` into the `Derived` class and performing addition, subtraction, and division.
