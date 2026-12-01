# Encapsulation in OOP

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Implement a Person class that demonstrates encapsulation. This class should have two “private” attributes:

- name (string) with a default value of “Guest”.
- age (integer) with a default value of 18.

The class should provide public methods to access and modify these private attributes:

- Getter Methods: getName() and getAge()
- Setter Methods: setName(name) and setAge(age)

 **Note:**  You only need to implement the Person class. Input reading, method calls, and printing the output are all handled by the driver code.

 **Example:** 

```
Input: Function calls: [Person(), getName(), setName("John"), setAge(21), getName(), getAge()]
Output: Guest John 21
Explanation: A new Person starts with the default name “Guest”. After the setters, the name becomes “John” and the age becomes 21.
```

## Solution

**Language:** Python  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-01T17:13:51.397Z  

```py
class Person:
    def __init__(self, name="Guest", age=18):
        self.__name = name
        self.__age = age

    def getName(self):
        return self.__name

    def getAge(self):
        return self.__age

    def setName(self, name):
        self.__name = name

    def setAge(self, age):
        self.__age = age
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/encapsulation-in-python/1)