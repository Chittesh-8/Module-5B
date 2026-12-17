## CHITTESH R (26018514)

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

# 4. Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim
To create and display a **DataFrame** using the **Pandas** library from a given dictionary, and apply custom index labels.

## 🧠 Algorithm
1. Import `pandas` and `numpy`.
2. Define dictionary `exam_data` with keys `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. Create custom index labels `labels`.
4. Use `pd.DataFrame(exam_data, index=labels)` and print the DataFrame.

## 💻 Program
```py
import pandas as pd
import numpy as np
exam_data={
    'name': ['Anastasia', 'Dima', 'Katherine', 'James', 'Emily'],
    'score': [12.5, 9, 16.5, np.nan, 9],
    'attempts': [1, 3, 2, 3, 2],
    'qualify': ['yes', 'no', 'yes', 'no', 'no']
}
labels=['a', 'b', 'c', 'd', 'e']
df=pd.DataFrame(exam_data, index=labels)
print(df)
```

## Output
![Output](images/m5_p4.png)

## Result
Successfully created and displayed a **Pandas DataFrame** with custom index labels.

# 5. Pandas Program: Join Two DataFrames Along Rows

## 🎯 Aim
To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation).

## 🧠 Algorithm
1. Import the `pandas` library.
2. Create `student_data1` and `student_data2` DataFrames.
3. Use `pd.concat([student_data1, student_data2], axis=0)` to concatenate row-wise.
4. Print the combined DataFrame.

## 💻 Program
```py
import pandas as pd
student_data1=pd.DataFrame({
    'student_id': ['S1', 'S2'],
    'name': ['Danniella Fenton', 'Ryder Storey'],
    'marks': [200, 210]
})
student_data2=pd.DataFrame({
    'student_id': ['S4', 'S5'],
    'name': ['Scarlette Fisher', 'Carla Williamson'],
    'marks': [201, 200]
})
result_data=pd.concat([student_data1, student_data2], axis=0)
print(result_data)
```

## Output
![Output](images/m5_p5.png)

## Result
Successfully wrote a **Pandas** program to join two DataFrames along rows.
