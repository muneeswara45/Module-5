# Hierarchical Inheritance in Python

## 🎯 Aim

To write a Python program that demonstrates **Hierarchical Inheritance** by creating a base class `Details` and two derived classes, `Employee` and `Patient`, to input and display their respective details.

## 📘 Description

- **Base Class: `Details`**
  - Stores common attributes such as `name` and `age`.
  - Provides methods to get and display common details.

- **Derived Class 1: `Employee`**
  - Inherits from `Details`.
  - Stores `employee_id` and `department`.
  - Displays employee details.

- **Derived Class 2: `Patient`**
  - Inherits from `Details`.
  - Stores `patient_id` and `disease`.
  - Displays patient details.

## 🧠 Algorithm

1. Start the program.
2. Create a base class named `Details` with common attributes `name` and `age`.
3. Define methods to get and display the common details.
4. Create the `Employee` class that inherits from `Details`.
5. Add employee-specific attributes such as `employee_id` and `department`.
6. Create the `Patient` class that inherits from `Details`.
7. Add patient-specific attributes such as `patient_id` and `disease`.
8. Get input for employee and patient details.
9. Display the details using the respective class methods.
10. Stop the program.

## 💻 Program

```python
class Details:
    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))


class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def displayEmployeeDetails(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def displayPatientDetails(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


emp = Employee()
emp.getEmployeeDetails()
emp.displayEmployeeDetails()

pat = Patient()
pat.getPatientDetails()
pat.displayPatientDetails()
```

## 📤 Sample Output

```text
Enter name: Arun
Enter age: 25
Enter employee ID: E101
Enter department: Mechanical

Employee Details
Name: Arun
Age: 25
Employee ID: E101
Department: Mechanical

Enter name: Kumar
Enter age: 45
Enter patient ID: P201
Enter disease: Fever

Patient Details
Name: Kumar
Age: 45
Patient ID: P201
Disease: Fever
```

## ✅ Result

Thus, the Python program successfully demonstrates **Hierarchical Inheritance** by using one base class (`Details`) and two derived classes (`Employee` and `Patient`) to input and display their respective details.</
