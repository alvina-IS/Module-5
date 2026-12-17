# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
Add code here

```
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        # pass name up to Parent first
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        # pass name and age up through Child
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


person_name = input("Enter name: ")
person_age = int(input("Enter age: "))
person_location = input("Enter location: ")

person = Grandchild(person_name, person_age, person_location)

print("Name:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```


## Sample Output

<img width="358" height="208" alt="image" src="https://github.com/user-attachments/assets/bc533c87-c504-4280-989b-1c27600b3a37" />

## Result
Thus, a Python program demonstrating multilevel inheritance across Parent, Child, and Grandchild classes to read and display a person's name, age, and location was written, executed, and verified successfully.
