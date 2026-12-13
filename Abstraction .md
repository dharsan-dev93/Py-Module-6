# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program

from abc import ABC, abstractmethod import math

class Shape(ABC): @abstractmethod def calculate_area(self): pass

class Rectangle(Shape): def init(self, length=5, breadth=3): self.length = length self.breadth = breadth
```
def calculate_area(self):
    return self.length * self.breadth
```
class Circle(Shape): def init(self, radius=4): self.radius = radius

```
def calculate_area(self):
    return math.pi * (self.radius ** 2)
```
rect = Rectangle() circ = Circle()

print(rect.calculate_area()) print(circ.calculate_area())

## Output
<img width="422" height="670" alt="26" src="https://github.com/user-attachments/assets/fa080bf5-a206-48b3-9964-aaa2877fc124" />

## Result
