<div align="center">

# NumPy Basics 01

**A hands-on introduction to numerical computing with Python**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Beginner Friendly](https://img.shields.io/badge/Beginner%20Friendly-7C3AED?style=for-the-badge)

<img src="https://media.licdn.com/dms/image/v2/D5612AQFSTglfKdI9eg/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1708971797430?e=2147483647&amp;v=beta&amp;t=iZKe_LBwW0NSHcz1V9_LsKskeje_BYusBCoctWYnWJ0" alt="NumPy Basics cover image" width="760">

</div>

---

**NumPy**, short for **Numerical Python**, is an open-source Python library for numerical computing. Its main data structure is the **NumPy array**, which lets you perform calculations on many values at once.

## 🧭 Quick Navigation

[Installation](#-install-numpy) · [Arrays](#-create-numpy-arrays) · [Operations](#-array-operations) · [Shape and Size](#-shape-dimensions-and-size) · [Reshape and Flatten](#-reshape-and-flatten) · [Dot Product](#-dot-product) · [Broadcasting](#-broadcasting)

---

## 🟦 Install NumPy

Open the **PowerShell** terminal in VS Code and run these commands from your project folder.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install numpy
```

> **Why use a virtual environment?** It keeps this project's dependencies separate from other Python projects.

## 🟪 Create NumPy Arrays

A NumPy array stores elements using a single data type, called its **`dtype`**. Pass a Python list to `np.array()` to create an array.

> **Follow along:** Run the Python examples from top to bottom in the same file or notebook.

```python
import numpy as np

# 1-D array
arr = np.array([10, 20, 30, 40])
print(arr)  # [10 20 30 40]

# 2-D array with two rows and three columns
matrix = np.array([[1, 2, 3], [4, 5, 6]])
print(matrix)
# [[1 2 3]
#  [4 5 6]]

# Arrays filled with zeros or ones
print(np.zeros(3, dtype=int))  # [0 0 0]
print(np.ones(3, dtype=int))   # [1 1 1]
```

### Python List vs. NumPy Array

| Feature | Python list | NumPy array |
| :--- | :--- | :--- |
| **Data types** | Can contain mixed types | Uses a single `dtype` |
| **Typical use** | General-purpose collections | Numerical data and calculations |
| **`+` operator** | Joins two lists | Adds corresponding values in arrays with compatible shapes |
| **Speed and memory** | General-purpose storage | Often faster and more memory-efficient for large numerical datasets |

## 🟩 Array Operations

**Vectorization** lets you apply an operation to every element without writing a Python loop.

```python
print(arr + 5)   # Addition       → [15 25 35 45]
print(arr - 5)   # Subtraction    → [ 5 15 25 35]
print(arr * 2)   # Multiplication → [20 40 60 80]
print(arr ** 2)  # Power          → [ 100  400  900 1600]
```

### Indexing and Slicing

**Indexing** selects one element. **Slicing** selects a range. Indexes start at `0`, and a slice excludes its stop index.

```python
print(arr[0])    # First element        → 10
print(arr[1:3])  # Elements at 1 and 2  → [20 30]
```

### Boolean Masking

A **Boolean mask** keeps the elements that satisfy a condition.

```python
numbers = np.array([1, 2, 3, 4, 5, 6])

print(numbers[numbers % 2 == 0])  # Even numbers → [2 4 6]
print(numbers[numbers % 2 != 0])  # Odd numbers  → [1 3 5]
```

## 🟨 Shape, Dimensions, and Size

| Attribute | What it tells you | Result for `matrix` |
| :--- | :--- | :--- |
| **`.shape`** | Length of each axis | `(2, 3)` |
| **`.ndim`** | Number of dimensions | `2` |
| **`.size`** | Total number of elements | `6` |

For a **2-D array**, `.shape` gives `(rows, columns)`. For a **1-D array** with four elements, it gives `(4,)`.

```python
print(matrix.shape)  # (2, 3)
print(matrix.ndim)   # 2
print(matrix.size)   # 6
```

## 🟧 Reshape and Flatten

**`reshape()`** changes the shape while keeping the same number of elements. **`flatten()`** returns a 1-D copy of the array.

```python
# np.arange(1, 17) creates the integers from 1 through 16.
grid = np.arange(1, 17).reshape(4, 4)
print(grid.shape)  # (4, 4)

print(matrix.flatten())  # [1 2 3 4 5 6]
```

## 🟥 Dot Product

For two 1-D arrays of equal length, the **dot product** multiplies matching elements and adds the results.

```python
a = np.array([1, 2, 3])
b = np.array([10, 11, 12])

print(np.dot(a, b))  # (1 × 10) + (2 × 11) + (3 × 12) = 68
```

## 🟦 Broadcasting

**Broadcasting** lets NumPy perform operations on arrays with different but compatible shapes. Here, `marks` has shape `(2, 3)` and `bonus` has shape `(3,)`. NumPy adds the three bonus values to each row of marks.

```python
marks = np.array([[70, 80, 90], [60, 75, 85]])
bonus = np.array([5, 2, 3])

print(marks + bonus)
# [[75 82 93]
#  [65 77 88]]
```