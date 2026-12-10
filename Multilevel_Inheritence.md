# Multilevel Inheritance Example in Python

## 🎯 Aim

To write a Python program that demonstrates **Multilevel Inheritance** by collecting and displaying a person's name, age, and location using three levels of inheritance.

## 📘 Description

- **Parent Class: `Parent`**
  - Initializes the `name` attribute using the constructor `__init__()`.
  - Provides the `getName()` method to return the name.

- **Child Class: `Child`**
  - Inherits from `Parent`.
  - Initializes the `age` attribute using `super()`.
  - Provides the `getAge()` method to return the age.

- **Grandchild Class: `Grandchild`**
  - Inherits from `Child`.
  - Initializes the `location` attribute using `super()`.
  - Provides the `getLocation()` method to return the location.

## 🧠 Algorithm

1. Start the program.
2. Create a parent class named `Parent` with a constructor to initialize `name`.
3. Define the `getName()` method to return the name.
4. Create a child class named `Child` that inherits from `Parent`.
5. Use `super()` to initialize the name and add the `age` attribute.
6. Define the `getAge()` method to return the age.
7. Create a grandchild class named `Grandchild` that inherits from `Child`.
8. Use `super()` to initialize the name and age, and add the `location` attribute.
9. Define the `getLocation()` method to return the location.
10. Get input for name, age, and location.
11. Create an object of the `Grandchild` class.
12. Display all details using the class methods.
13. Stop the program.

## 💻 Program

```python
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

obj = Grandchild(name, age, location)

print("Name:", obj.getName())
print("Age:", obj.getAge())
print("Location:", obj.getLocation())
```

## 📤 Sample Output

```text
Enter name: Arun
Enter age: 21
Enter location: Chennai
Name: Arun
Age: 21
Location: Chennai
```

## ✅ Result

Thus, the Python program successfully demonstrates **Multilevel Inheritance** using three levels of classes: `Parent`, `Child`, and `Grandchild`. The `super()` function is used to initialize attributes from the parent classes.
