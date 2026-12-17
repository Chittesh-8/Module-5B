# 2. NumPy Program: Find Indices Where x >= y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. Import the NumPy library.
2. Define two NumPy arrays `x` and `y` with the same shape.
3. Use `np.where(x >= y)` to get the indices where `x >= y`.
4. Print the indices.

## 💻 Program
```py
import numpy as np
x=np.array([10, 20, 30, 40])
y=np.array([15, 20, 25, 50])
print("x >= y indices:", np.where(x >= y)[0])
```

## Output
![Output](images/m5_p2.png)

## Result
Successfully wrote a Python program to find indices where elements in `x` are greater than or equal to `y`.
