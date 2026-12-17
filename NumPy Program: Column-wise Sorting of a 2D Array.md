# 1. NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm
1. Import the NumPy library.
2. Create a 2D NumPy array.
3. Use `np.sort(arr, axis=0)` to sort each column in ascending order.
4. Print the original array and the column-wise sorted array.

## 💻 Program
```py
import numpy as np
arr=np.array([[3, 2, 4], [1, 5, 0], [2, 8, 6]])
print("Original array:")
print(arr)
sorted_arr=np.sort(arr, axis=0)
print("Column-wise sorted array:")
print(sorted_arr)
```

## Output
![Output](images/m5_p1.png)

## Result
Successfully wrote a **NumPy** program to sort elements column-wise in a 2D array.
