# Method Overriding

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

Implement classes  **Employee**  and  **SalesEmployee**  to demonstrate method overriding.

Employee has following attributes:

- id (int),
- salary (int),
- A constructor with parameters id and salary and,
- A method getInfo() returning the string “EmployeeID:{id} Salary:{salary}”.

SalesEmployee inherits from Employee with an additional attributes:

- sales (int, defaults to 0 if not provided),
- A constructor with parameters id, salary and sales, and calls constructor of Employee with id and salary,
- Overrides getInfo() to return the string “EmployeeID:{id} Salary:{salary} Sales:{sales}”.

 **Note:**  The driver code handles class instantiation and output printing.

 **Examples:** 

```
Input: id = 103, salary = 70000, sales = 300
Output: EmployeeID:103 Salary:70000
        EmployeeID:103 Salary:70000 Sales:300
Explanation: Employee returns its own info string. SalesEmployee overrides getInfo() to add the sales value, so its output includes Sales:300.

```

```
Input: id = 7, salary = 25000, sales = 0

Output: EmployeeID:7 Salary:25000
        EmployeeID:7 Salary:25000 Sales:0

Explanation: Employee returns its own info string. SalesEmployee has sales 0, and its overridden getInfo() still prints Sales:0.
```

## Solution

**Language:** Python  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-01T17:11:43.475Z  

```py
class Employee:

  def __init__(self, id, salary):
    self.id = id
    self.salary = salary

  def getInfo(self):
    return f"EmployeeID:{self.id} Salary:{self.salary}"


class SalesEmployee(Employee):

  def __init__(self, id, salary, sales=0):
    super().__init__(id, salary)
    self.sales = sales

  def getInfo(self):
    return f"{super().getInfo()} Sales:{self.sales}"
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/method-overriding-in-python/1)