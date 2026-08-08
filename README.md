
# CSE 413 – Simulation & Modeling Lab

This repository contains the implementations of **Lab Assignment 01** and **Lab Assignment 02** for **CSE 413: Simulation & Modeling Lab**.

The labs use Python scientific-computing libraries including **NumPy, SymPy, Matplotlib, and Seaborn** for numerical computation, matrix operations, vector manipulation, random number generation, visualization, and matrix analysis.

---

## 📌 Course Information

- **Course Title:** Simulation & Modeling Lab
- **Course Code:** CSE 413
- **Course Teacher:** Audity Ghosh
- **Department:** Computer Science & Engineering
- **University:** University of Information Technology and Sciences (UITS)

---

## 👨‍🎓 Student Information

- **Name:** Zannatul Nayem
- **Section:** B1
- **ID:** 0432320005101063

---

# 📚 Lab Assignments

## Lab Assignment 01

### 📖 About

Lab 01 introduces fundamental scientific-computing techniques using Python. It focuses on numerical computations, mathematical functions, matrices, vectors, random number generation, and visualization.

### 🎯 Learning Objectives

- Understand NumPy arrays and matrices
- Apply mathematical functions on scalars and matrices
- Perform vector operations efficiently
- Generate random numbers
- Visualize numerical data using Seaborn
- Develop problem-solving skills using Python

### 📚 Topics Covered

#### 1. Python Scientific Libraries

- NumPy
- SymPy
- Matplotlib
- Seaborn

#### 2. Scalar Mathematical Functions

- Sine
- Cosine
- Tangent
- Inverse Trigonometric Functions
- Exponential Function
- Logarithm
- Absolute Value

#### 3. Matrix Operations

- 2 × 2 Matrix
- 3 × 2 Matrix

#### 4. Vector Operations

- Maximum value
- Minimum value
- Maximum index
- Minimum index
- Sum
- Product
- Ascending sorting
- Descending sorting

#### 5. Floating-Point Matrix

- Sorting floating-point matrices

#### 6. Random Number Generation

Floating-point random numbers are generated using:

```python
numpy.random.uniform()
```

#### 7. Data Visualization

A heatmap visualization is created using **Seaborn**.

---

## Lab Assignment 02 — Unique Matrix Value Investigation

### 📖 About

Lab 02 investigates how changing a single value in a matrix affects important matrix properties.

A personal 2 × 2 matrix is generated from the last two digits of the student's ID. The original matrix is analyzed, one element is increased by `+1`, and the modified matrix is analyzed again.

### 🎯 Learning Objectives

- Create a personal matrix using the student ID
- Calculate matrix shape, determinant, rank, eigenvalues, eigenvectors, and inverse
- Modify exactly one matrix element
- Re-analyze the modified matrix
- Compare the original and modified matrices
- Understand how a small value change affects matrix properties

### 🧮 Personal Matrix

Student ID:

```text
0432320005101063
```

Therefore:

```text
d1 = 3
d2 = 6
```

The matrix is defined as:

```text
A = [[d1 + 2, d2 + 1],
     [2d1,     d2 + 2]]
```

Result:

```text
A = [[5, 7],
     [6, 8]]
```

### 🔍 Analysis of Matrix A

The following properties are calculated:

- Shape
- Determinant
- Rank
- Eigenvalues
- Eigenvectors
- Inverse

Results:

```text
Shape:        (2, 2)
Determinant:  -2
Rank:         2

Eigenvalues:
[-0.15206735, 13.15206735]

Inverse:
[[-4.0,  3.5],
 [ 3.0, -2.5]]
```

### 🔄 Value Change Experiment

The element `A[0,0]` is increased by `+1`.

```text
5 → 6
```

The new matrix is:

```text
B = [[6, 7],
     [6, 8]]
```

### 🔍 Analysis of Matrix B

Results:

```text
Shape:        (2, 2)
Determinant:   6
Rank:          2

Eigenvalues:
[0.44256148, 13.55743852]

Inverse:
[[ 1.33333333, -1.16666667],
 [-1.0,         1.0]]
```

### 📊 Comparison

| Property | Matrix A | Matrix B |
|---|---:|---:|
| Shape | (2, 2) | (2, 2) |
| Determinant | -2 | 6 |
| Rank | 2 | 2 |
| Eigenvalues | -0.152, 13.152 | 0.443, 13.557 |
| Changed Element | — | A[0,0]: 5 → 6 |

### 📝 Explanation

#### Determinant

For a 2 × 2 matrix:

```text
det = ad - bc
```

For matrix A:

```text
det(A) = (5 × 8) - (7 × 6)
       = 40 - 42
       = -2
```

For matrix B:

```text
det(B) = (6 × 8) - (7 × 6)
       = 48 - 42
       = 6
```

Therefore, the determinant increased by `8`. Increasing the `(1,1)` element by `1` increases the determinant by the value of the `(2,2)` element, which is `8`.

#### Rank

The rank did not change:

```text
rank(A) = rank(B) = 2
```

Both matrices have non-zero determinants and are therefore full-rank 2 × 2 matrices.

#### Eigenvalues

The eigenvalues changed from approximately:

```text
A: [-0.152, 13.152]
B: [ 0.443, 13.557]
```

Changing the `(1,1)` element increased the trace from `13` to `14` and changed the determinant from `-2` to `6`. As a result, the characteristic equation changed and both eigenvalues changed.

#### Inverse

Both matrices are invertible because their determinants are non-zero.

Matrix B has a determinant of `6`, compared with `-2` for A. Since its determinant is farther from zero in magnitude, B is less sensitive to small numerical errors during inversion in this simple 2 × 2 case.

---

# 📂 Repository Structure

```text
.
├── SIM_Lab1_Zannatul_Nayem_063(B1).ipynb
├── SIM_Lab2_Zannatul_Nayem_0432320005101063.ipynb
└── README.md
```

---

# ⚙️ Requirements

Install the required Python packages:

```bash
pip install numpy sympy matplotlib seaborn
```

The notebooks can be run using:

- Jupyter Notebook
- Google Colab
- Any compatible Python 3 environment

---

# ▶️ Running the Notebooks

### Jupyter Notebook

```bash
jupyter notebook
```

Open either Lab 01 or Lab 02 notebook and run the cells sequentially.

### Google Colab

Upload the required `.ipynb` file to Google Colab and execute the cells from top to bottom.

---

# 📈 Expected Outcomes

After completing both labs, students gain practical experience in:

- Scientific computing with Python
- NumPy arrays and matrices
- Matrix and vector manipulation
- Numerical analysis
- Mathematical functions
- Random number generation
- Data visualization
- Eigenvalue and eigenvector analysis
- Matrix determinant, rank, and inverse
- Basic simulation and modeling techniques
- Understanding the effect of changing matrix values

---

# 👤 Author

**Zannatul Nayem**

**Student ID:** 0432320005101063  
**Section:** B1  
**Department:** Computer Science & Engineering  
**University of Information Technology and Sciences (UITS)**

---

# 📜 License

This repository is created for academic purposes as part of **CSE 413 – Simulation & Modeling Lab** at **UITS**.
