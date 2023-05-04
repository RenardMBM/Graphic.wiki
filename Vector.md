This page contains information about class ‘Vector‘. Vectors are special case of a matrix n $\times$ 1

# Initialization:

1. `Vector(size_t n)` – creates zero column vector with `n` rows and `1` column;
2. `Vector(size_t n, T value)` – creates matrix filled `value` with `n` rows and `1` column;
3. `Vector(const std::vector<std::vector<T>> &vec)` – create column vector with `vec.size()` rows, `1` column and values from `vec`;
4. `Vector(const std::vector<T> &vec)` – create row vector with `1` row, `vec.size()` column and values from `vec`;

# Attributes:
1. `isTransposed` – boolean value means Vector is row;

# Using:
1. `floatType` – type to be set at probabilistic appearance of non-integer value;
3. `T` - type of vector's values;

# Methods:
1. `sizeType size()` – size of vector (count of vector's values);
4. `floatType length()` – sqrt of scalar product vector with itself;
5. `Vector<floatType> normalize()` – create new normalized vector;

# Operatores:
1. `==` – true if sizes and values of vectors are the same;
2. `(+-/)*= scalar` – everyone element of vector `(+-/)*= scalar`;
3. `-` – returns new vector with everyone element `* -1`;
4. `(+)-= Vector` – updates self's values: $self_i(+)-=other_i$ ;
5. `*= Vector/Matrix` – updates self to product on Vector / Matrix; 
6. `scalar / Vector` – new vector with `i` element: ${scalar} / {self_i}$ ;
7. `[i]` – returns value with index `i`
8. `<<` – prints row by row the elements of the vector separated by spaces;
9. `>>` – reads row by row the elements of the vector separated by spaces;


# Usage 
```cpp
#include <iostream>
#include "Vector"

int main(){
    Vector<long long> vec(2, 1);
    std::cout << vec;
    return 0;
}

/*
1
1
*/
```