# Inheritance in OOP

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Implement the classes  **Employee** and  **SalesEmployee** to demonstrate inheritance in Java.

- Employee contains attributes id (int) and salary (int), initialized via constructor Employee(id, salary).
- SalesEmployee inherits from Employee, contains an attribute sales (int), and its constructor SalesEmployee(id, salary, sales) invokes Employee's constructor to initialize inherited fields and sets sales.

 **Note:**  The driver code handles instantiation and output printing.

 **Examples:** 

```
Input: id = 14, salary = 30000, sales = 20
Output: 
14 30000
14 30000 20
Explanation: Employee has id 14 and salary 30000. SalesEmployee inherits id and salary and has sales 20.
```

```
Input: id = 101, salary = 50000, sales = 0
Output:
101 50000
101 50000 0
Explanation: Employee has id 101 and salary 50000. SalesEmployee inherits id and salary and has sales 0.
```

## Solution

**Language:** Python  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-01T17:15:17.115Z  

```py
class Employee:
    def __init__(self, id, salary):
        self.id = id
        self.salary = salary


class SalesEmployee(Employee):
    def __init__(self, id, salary, sales):
        super().__init__(id, salary)
        self.sales = sales
        
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/inheritance-in-java/1)