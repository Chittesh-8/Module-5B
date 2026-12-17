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
