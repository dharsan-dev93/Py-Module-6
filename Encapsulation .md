# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
class Rectangle: def init(self, length=5, breadth=3): self.__length = length self.__breadth = breadth self.display()
```
def display(self):
    print(self.__length)
    print(self.__breadth)
```
rect = Rectangle()
## Output
<img width="485" height="361" alt="27" src="https://github.com/user-attachments/assets/a7906cb6-5f2b-4139-84e3-8f8fa7cafd78" />

## Result
