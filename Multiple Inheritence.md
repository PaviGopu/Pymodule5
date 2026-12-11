# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
class Calculation1:

    def Summation(self, a, b):
    
        return a + b


class Calculation2:

    def Subtraction(self, a, b):
    
        return a - b


class Derived(Calculation1, Calculation2):

    def Division(self, a, b):
    
        return a / b


def read_number(prompt):

    value = input(prompt)
    
    if "." in value:
    
        return float(value)
        
    return int(value)


a = read_number("Enter first number: ")

b = read_number("Enter second number: ")

result = Derived()

print(result.Summation(a, b))

print(result.Subtraction(a, b))

print(result.Division(a, b))
## Output Example
<img width="676" height="202" alt="Screenshot 2026-12-11 160335" src="https://github.com/user-attachments/assets/c6d39ed5-0d09-4e17-9b5d-f9afe5266a53" />

