# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b

print(f(a, b))
```

## Output
```
Enter first number: 8
Enter second number: 12
20
```
## Result
The Python program defines a lambda function f taking arguments a and b to return a + b, then calls f(a, b) with user-entered integers and prints their sum.
