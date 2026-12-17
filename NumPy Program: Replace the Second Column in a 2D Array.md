# 3. NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. Import the NumPy library.
2. Define a 2D NumPy array and a new column array.
3. Use `np.delete()` to remove the second column (index 1).
4. Use `np.insert()` to insert the new column at index 1.
5. Print the updated array.

## 💻 Program
```py
import numpy as np
arr=np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
new_col=np.array([10, 20, 30])
arr=np.delete(arr, 1, axis=1)
arr=np.insert(arr, 1, new_col, axis=1)
print("Updated array:")
print(arr)
```

## Output
![Output](images/m5_p3.png)

## Result
Successfully wrote a **NumPy** program to replace the second column in a 2D array.
