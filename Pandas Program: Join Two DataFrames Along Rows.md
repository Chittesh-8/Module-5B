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
