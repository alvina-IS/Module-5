# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program

Add code here

```
class Student:
    def __init__(self, name):
        # storing the student name in self.a
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print(f"Welcome, {self.a}!")


student_name = input("Enter student name: ")
s = Student(student_name)
s.show()
```

## Output

<img width="506" height="135" alt="image" src="https://github.com/user-attachments/assets/7f12a771-41af-4e7a-92bb-2b1a7cb9b235" />


## Result
Thus, a Python program defining a Student class with a constructor and a show method to display a welcome message with the user-provided student name was written, executed, and verified successfully.
