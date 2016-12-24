# 1. **MESH**

**`function [vertex,cell] = mesh_generate(mesh_size)`**   

**Input:** `mesh_size`, which is the side length of a cell. It should be a number between 0 and 1. We want to use at the beginning a square as geometry of a cell. Later on we want to expand it also to triangles.
  
**Output:** We will get two matrices. One matrix is the `vertex` matrix. It has two rows. The i-th column represents the i-th vertex in lexicographical order. In the first row of the matrix we have the x value's and in the 2nd row we have the y-value's.
The 2nd matrix is a `cell` matrix. The i-th column represents the i-th cell in lexicographical order. The matrix has 4 rows. Each row represents the number of a vertex, also in lexicographical order.

# 2. **SHAPE FUNCTIONS**

**`function [SF] = sf_generate(polynomial_deg)`**   

**Input:** `polynomial_deg`is the dimension of the polynomial space we want to use.

**Output:** `SF`is a matrix which represents in the i-th column the shape function on the i-th node of the reference cell. The shape function is just an element of our polynomial space, therefore a polynomial. That is why we can represent the function just as a vector of the coefficients. 

***

**`function [dx_SF , dy_SF] = sf_derivate(SF)`**   

**Input:** `SF`is the output of our function `sf_generate(polynomial_deg)`. Therefore SF is just a matrix which represents the shape functions on a reference cell.

**Output:** `dx_SF`and `dy_SF` are two matrices of the same shape like `SF` but contain the coefficients of the derivates.


# 3. **STIFFNESS MATRIX**

**`function [SM] = sm_assemble_global(cell_counter, SF)`**   

**Input:** `cell_counter`is the number of columns of the matrix `cell`. `SF`is the matrix of the shape functions on the reference cell.

**Output:** `SM`is the stiffness matrix of our finite element method.

# 4. **NODE**

**`function [node] = node_generate(polynomial_deg, mesh_size)`**   

**Input:** `polynomial_deg`is the dimension of the polynomial space. `mesh_size`is the side length of a cell.

**Output:** `node`is a matrix which contains the x and y value's of a node. The nodes are ordered in lexicographical order. 

***

**`function [cell_nr, shape_function] = node_basis(node_number, vertex, cell, node, polynomial_deg)`**   

**Input:** 
* `node_number`is the number of the node we want to obtain the shape function for.
* `vertex` is the vertex matrix
* `cell` is the cell matrix
* `node`is the node matrix
* `polynomial_deg`is the dimension of polynomial space

**Output:** 
* `cell_nr` is a vector containing the number of cells which contain the node with number `node_number` 
* `shape_function` is a matrix containing for each cell the shape function on that node.

# 5. **RIGHT HAND SIDE**

# 6. **LINEAR SYSTEM SOLVER**

# 7. **TESTING**

# 8. **ERROR ANALYSIS**

# 9. **MODEL**

# 10. ** HELP FUNCTIONS **