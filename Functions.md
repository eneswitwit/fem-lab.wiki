# 1. **MESH**

**`function [vertex,cell] = mesh_generate(mesh_size)`**   

**Input:** `mesh_size`, which is the side length of a cell. It should be a number between 0 and 1. We want to use at the beginning a square as geometry of a cell. Later on we want to expand it also to triangles.
  
**Output:** We will get two matrices. One matrix is the `vertex` matrix. It has two rows. The i-th column represents the i-th vertex in lexicographical order. In the first row of the matrix we have the x value's and in the 2nd row we have the y-value's.
The 2nd matrix is a `cell` matrix. The i-th column represents the i-th cell in lexicographical order. The matrix has 4 rows. Each row represents the number of a vertex, also in lexicographical order.

***

**`function [vertex,cell] = mesh_generate(mesh_size)`**   

**Input:** `mesh_size`, which is the side length of a cell. We want to use at the beginning a square as geometry of a cell. Later on we want to expand it also to triangles.
  
**Output:** We will get two matrices. One matrix is the `vertex` matrix. It has two rows. The i-th column represents the i-th vertex in lexicographical order. In the first row of the matrix we have the x value's and in the 2nd row we have the y-value's.
The 2nd matrix is a `cell` matrix. The i-th column represents the i-th cell in lexicographical order. The matrix has 4 rows. Each row represents the number of a vertex, also in lexicographical order.


# 2. **SHAPE FUNCTIONS**

# 3. **STIFFNESS MATRIX**

# 4. **NODE**

# 5. **LINEAR SYSTEM SOLVER**