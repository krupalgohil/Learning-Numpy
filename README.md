# 🚀 Learning NumPy  

Hi! I’m **Krupal Gohil**, a B.Tech CSE student (2026 batch), passionate about **Python programming and data analysis**.  
This repository is dedicated to learning and practicing **NumPy**, the fundamental library for numerical computing in Python.  

---

## ✨ Skills & Topics Learned in NumPy

- Creating and manipulating arrays: `np.array`, `np.arange`, `np.linspace`  
- Indexing and slicing 1D & 2D arrays  
- Boolean masking and filtering (`arr[arr > value]`, `np.where`)  
- Aggregations: `sum()`, `mean()`, `min()`, `max()`, `argmax()`, `argmin()`  
- Sorting, ranking, and reshaping arrays  
- Arithmetic and vectorized operations  
- Stage-wise problem solving: Basic → Intermediate → Advanced → Challenge  
- Working with real-world datasets (employee, sales, finance)  

---

## 📊 Projects & Practice

- **Employee Dataset Analysis:** Slicing, indexing, filtering, and salary analysis  
- **Practice Sets:** Stage-wise NumPy exercises with conditions, masks, and aggregations  
- **Example Tasks:**  
  - Find employees with Age > 30  
  - Extract salaries by Department  
  - Identify highest and second-highest salaries  
  - Boolean selection and conditional indexing  

---

## 📒 Example Code
```python
import numpy as np

# Employee dataset: [EmployeeID, Age, Salary, DepartmentID]
data = np.array([
    [101, 25, 50000, 1],
    [102, 30, 60000, 2],
    [103, 28, 55000, 1],
])

# Boolean filtering: Employees with Salary > 50000
high_salary = data[data[:,2] > 50000]
print(high_salary)

# Output:
# [[102 30 60000 2]
#  [103 28 55000 1]]
