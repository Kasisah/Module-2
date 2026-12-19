# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

File: [`Question-2.py`](Question-2.py)

```python
# Functions in Python: Modulo Calculator

def result(a, b):
    mod = a % b
    print("Modulo of", a, "and", b, "is:", mod)

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))
result(num1, num2)
```

## Output

![Module-2 Question 2 Output](screenshots/Question-2.png)

## Result

Thus, the Python program using a function to compute and display the modulo of two integers was written, executed, and the output was verified successfully.
