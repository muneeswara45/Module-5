# Constructors in Python: Welcome Message with Student Name

## 🎯 Aim

To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student's name provided by the user.

## 🧠 Algorithm

1. Get the student's name as input from the user.
2. Define a class named `Student`.
3. Create a default constructor (`__init__`) inside the class.
4. Assign the student name to an instance variable `self.a`.
5. Define a method named `show`.
6. Inside the `show` method:
   - Print `"This is non-parameterized constructor"`.
   - Display a welcome message with the student's name.
7. Create an object of the `Student` class.
8. Call the `show()` method using the object.
9. End the program.

## 🧾 Program

```python
class Student:
    def __init__(self):
        self.a = input()

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)

obj = Student()
obj.show()
```

## 📤 Output

**Example:**

```text
Input:
Muneeswaran

Output:
This is non-parameterized constructor
Welcome Muneeswaran
```

## ✅ Result

Thus, the Python program to create a `Student` class using a default constructor and display a welcome message with the student's name was successfully executed.
