This page contains information about class ‘VectorSpace‘. Vector spaces are spaces with a basis and given vector and scalar products

# Initialization:

1. `VectorSpace(const std::vector<Vector<T>> &basis)` – creates a vector space with a basis of vectors from `basis`;

# Using:
1. `floatType` – type to be set at probabilistic appearance of non-integer value;
2. 'Vector initializations';


# Methods:
1. `floatType scalar_product(const Vector<T> &first, const Vector<T> &second)` – scalar product of two vectors using the Gram matrix;
2. `Vector<T> vector_product(const Vector<T> &first, const Vector<T> &second)` – vector product of two vectors in this space;
3. `Vector<T> as_vector(const Point<T> &pt)` – representation of a point in this space, specified as a vector


# Operatores:
1. `==` – true if basуs of vector spaces are the same;

# Usage 
```cpp
#include <iostream>
#include "VectorSpace.h"

int main(){
    VectorSpace<long long> vp({Vector<long long>({1,0}), Vector<long long>({0,1})});
    std::cout << vp.scalar_product(Vector<long long>({1,2}), Vector<long long>({2,1}));
    return 0;
}
/*
4
*/
```




