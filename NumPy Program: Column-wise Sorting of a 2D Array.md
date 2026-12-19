# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program

```python
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print(f"Enter {cols} elements per row separated by spaces:")
data = [list(map(int, input(f"Row {i + 1}: ").split())) for i in range(rows)]
arr = np.array(data)

sorted_arr = np.sort(arr, axis=0)

print("\nOriginal Array:")
print(arr)
print("\nColumn-wise Sorted Array:")
print(sorted_arr)
```

## Output

![Output Screenshot](outputs/numpy_column_wise_sorting.png)

## Result

Thus, the NumPy program to sort each column of a 2D array in ascending order using `np.sort()` with `axis=0` was executed successfully and the output was verified.
