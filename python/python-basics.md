# 🐍 Python Basics Cheatsheet

A quick reference for beginners learning Python. Covers variables, data types, control flow, functions, and more.

---

## 🧮 Variables & Data Types

```python
name = "Alice"         # String
age = 25               # Integer
height = 5.9           # Float
is_active = True       # Boolean

Use type() to check data type:

print(type(name))  # <class 'str'>


---

## 🔤 String Operations

greeting = "Hello"
name = "Bob"

# Concatenation
message = greeting + ", " + name
print(message)

# f-strings
print(f"{greeting}, {name}!")

# Common methods
print(name.upper())      # "BOB"
print(name.lower())      # "bob"
print(name.startswith("B"))  # True


---

## 📦 Data Structures

Lists

fruits = ["apple", "banana", "cherry"]
fruits.append("orange")
fruits.remove("banana")
print(fruits[0])  # apple

Tuples (immutable lists)

colors = ("red", "green", "blue")

Dictionaries

user = {"name": "Alice", "age": 30}
user["location"] = "USA"
print(user["name"])

Sets

unique = {1, 2, 3, 3}
print(unique)  # {1, 2, 3}


---

## 🔁 Control Flow

If/Elif/Else

if age < 18:
    print("Minor")
elif age < 60:
    print("Adult")
else:
    print("Senior")

Loops

# For loop
for fruit in fruits:
    print(fruit)

# While loop
count = 0
while count < 3:
    print(count)
    count += 1


---

## 🔧 Functions

def greet(name="World"):
    return f"Hello, {name}!"

print(greet())
print(greet("Alice"))


---

## 📚 Modules & Imports

import math
print(math.sqrt(16))      # 4.0
print(math.pi)            # 3.14159...


---

## 🧰 Essential Functions

len()      # Length
type()     # Type
sum()      # Sum of iterable
max(), min()  # Largest/smallest value
sorted()   # Sort a list
input()    # Get user input (as string)


---

## 🧾 Type Conversion

int("5")        # 5
float("3.14")   # 3.14
str(100)        # "100"
list("abc")     # ['a', 'b', 'c']


---

## 🐛 Error Handling

try:
    num = int(input("Enter a number: "))
    print(10 / num)
except ZeroDivisionError:
    print("Cannot divide by zero.")
except ValueError:
    print("Please enter a valid number.")


---

## 📁 File Operations

with open("data.txt", "r") as file:
    content = file.read()
    print(content)


---

## ✅ Boolean Logic

x = 10
y = 5

x > y      # True
x == 10    # True
x != y     # True

# Logical operators
x > 5 and y < 10     # True
x < 5 or y < 10      # True
not(x == y)          # True


---

## 💡 List Comprehensions

squares = [x**2 for x in range(5)]
print(squares)  # [0, 1, 4, 9, 16]


---

## 🧪 Complete Example

names = ["Alice", "Bob", "Charlie"]

for name in names:
    print(f"{name} has {len(name)} letters.")

---