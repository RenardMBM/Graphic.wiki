This page contains information about class ‘Matrix‘. Matricies are basic algebraic objects

# Initialization:

1. `Matrix(size_t n)` – creates zero square matrix with `n` rows and `n` columns;
2. `Matrix(size_t n, size_t m)` – creates zero matrix with `n` rows and `m` columns;
3. `Matrix(size_t n, size_t m, T value)` – creates matrix filled `value` with `n` rows and `m` columns;
4. `Matrix(const Matrix<T> &other)` – creates copy of other matrix same type of values;
5. `Matrix(const Matrix<T_other> &other)` – creates copy of other matrix other type of values (static_cast);
6. `Matrix(const std::vector<std::vector<T>> &other)` creates matrix with values from vector of vectors. Only for rectangle vectors of vectors;

# Attributes:
1. `size_t n, m` – count of matrix's rows and columns (protected);
2. `matrix` – vector of vectors values;

# Using:
1. `floatType` – type to be set at probabilistic appearance of non-integer value;
2. `sizeType` – type of matrix's size;
3. `T` - type of matrix's values;

# Methods:
1. `sizeType size()` – size of matrix (count of matrix's rows and columns);
2. `void transpose()` – transpose self;
3. `Matrix<T> transposed()` – transpose copy of self;
4. `Matrix<T> submatrix_except(size_t row, size_t col)` – sub matrix created except row with index `row` and column with index `col`;
5. `Matrix<T> get_minor(const std::vector<size_t> &rows, const std::vector<size_t> &columns)` – sub matrix created except `rows` and 'columns'
6. `Matrix<T> submatrix(size_t start_y, size_t start_x, size_t height, size_t width)` – sub matrix of rows `{start_y, …, start_y + height - 1}` and columns `{start_x, …, start_x + width - 1}`;
7. `Matrix<T> submatrix(size_t start_y, size_t start_x)` – sub matrix of rows `{start_y, … n - 1}` and columns `{start_x, …, m - 1}`;
8. `floatType det()` – calculates determinant;
9. `Matrix<T> inverse` – generates inverse matrix;
10. `floatType norm()` – second norm of matrix;
## Static methods:
11. `Matrix<T_new> identity(size_t n)` – generates identity matrix n×n
12. `Matrix<floatType> gram(const std::vector<Vector<T_vec>>& vecs)` – generates gram matrix ( scalar product $g_{i,j}=(\text{v}_i, \text{v}_j)$ );

# Operatores:
1. `==` – true if sizes and values of matrices are the same;
2. `(+-/)*= scalar` – everyone element of matrix `(+-/)*= scalar`;
3. `-` – returns new matrix with everyone element `* -1`;
4. `(+)-= Matrix` – updates self's values: $self_{i,j}(+)-=other_{i,j}$ ;
5. `*= Matrix` – updates self to product on matrix; 
6. `/= Matrix` – product on inverse Matrix with assignment;
7. `[i]` – returns row with index `i`: `std::vector<T>(m)`
8. `<<` – prints row by row the elements of the matrix separated by spaces;
9. `>>` – reads row by row the elements of the matrix separated by spaces;


# Usage 
```cpp
#include <iostream>
#include "Matrix.h"

int main(){
    Matrix<long long> mat(2, 2, 1);
    std::cout << mat;
    return 0;
}
/*
1 1
1 1
*/
```






