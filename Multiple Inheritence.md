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
Add code here

```
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        # float division so decimals stay intact
        return a / b


x = float(input("Enter first number: "))
y = float(input("Enter second number: "))

calc = Derived()

print("Addition:", calc.Summation(x, y))
print("Subtraction:", calc.Subtraction(x, y))
print("Division:", calc.Division(x, y))
```

## Output Example

<img width="352" height="177" alt="image" src="https://github.com/user-attachments/assets/2641b18f-5984-4597-a5fc-0d3012e6d19b" />

## Result
Thus, a Python program demonstrating multiple inheritance using Calculation1 and Calculation2 in a Derived class to compute addition, subtraction, and division was written, executed, and verified successfully.
