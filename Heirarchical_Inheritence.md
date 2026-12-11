# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
class Details:

    def __init__(self, name, age):
    
        self.name = name
        
        self.age = age

    def getName(self):
    
        print(self.name)
        
    def getAge(self):
    
        print(self.age)

class Employee(Details):

    def __init__(self, name, age, employee_id,department):
    
        super().__init__(name, age)
        
        self.employee_id = employee_id
        
        self.department = department

    def getEmployeeDetails(self):
    
        self.getName()
        
        self.getAge()
        
        print(self.employee_id)
        
        print(self.department)

class Patient(Details):

    def __init__(self, name, age, patient_id,disease):
    
        super().__init__(name, age)
        
        self.patient_id = patient_id
        
        self.disease = disease

    def getPatientDetails(self):
    
        self.getName()
        
        self.getAge()
        
        print(self.patient_id)
        
        print(self.disease)

Employee1 = Employee("John Doe", 30, "E123", "HR")

Patient1 = Patient("Jane Smith", 25, "P456", "Flu")

Employee1.getEmployeeDetails()

Patient1.getPatientDetails()
## Sample Output
<img width="722" height="217" alt="Screenshot 2026-12-11 155437" src="https://github.com/user-attachments/assets/fd07d1e8-51de-479f-9250-c6382ac28620" />

## Result
Thus the given hierarchical inheritance program is successfully done.
