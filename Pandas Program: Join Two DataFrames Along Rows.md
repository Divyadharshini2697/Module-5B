# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program


import pandas as pd

student_data1 = {
    'Name': ['Anu', 'Bala'],
    'Marks': [85, 90]
}

student_data2 = {
    'Name': ['Chitra', 'David'],
    'Marks': [95, 80]
}

df1 = pd.DataFrame(student_data1)

df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)

print(result)


## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/91636f31-334a-470a-8ca9-405aba7eecbb" />


## Result
Thus, the Python program to join two DataFrames along rows using the Pandas concat() function was successfully executed, and the expected output was obtained.
