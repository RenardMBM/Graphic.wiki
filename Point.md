This page contains information about class ‘Point‘. Points are basic algebraic objects

# Initialization:

1. `Point(const Vector<T> &other)` – creates point from vector;

# Using:
1. `floatType` – type to be set at probabilistic appearance of non-integer value;
2. 'Vector initializations';

# Methods:
1. `sizeType size()` – count of point's values (dim);


# Operatores:
1. `==` – true if sizes and values of points are the same;
2. `(+)-= Vector` – a point is created obtained by deposition of a vector;
3. `[i]` – returns coord with index `i`

# Usage 
```cpp
#include <iostream>
#include "Point.h"

int main(){
    Point<long long> p(2, 1);
    std::cout << p[0] << ' ' << p[1];
    return 0;
}
/*
1 1
*/
```





