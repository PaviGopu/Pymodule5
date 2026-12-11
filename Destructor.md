# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
class Demo:

    def __init__(self,status):
    
        self.status = status
        
    def get_status(self):
    
        print(self.status)
        
    def __del__(self):
    
        print("Destructor called, Demo object deleted.")

demo = Demo("Alive")

demo.get_status()

del demo
## 🧪 Output
<img width="675" height="232" alt="Screenshot 2026-12-11 154624" src="https://github.com/user-attachments/assets/e881837c-e5d7-48e7-a06c-ba9c40452765" />

## Result
Thus the python program to delete a object is successfully done.
