THIS PAGE IS WORK IN PROGRESS (COMMENTS AND CONTRIBUTIONS MORE THAN WELCOME!)
WOULD BE GREAT TO COMPARE THE FEATURE LIST WITH OTHER PACKAGES 

For comparison with other C++ array containters, see [Alternatives](https://github.com/blitzpp/blitz/wiki/Alternatives)

Major features:

- Header-only multi-dimensional (up to 11) matrix/array/tensor containers
<!---src-->
```c++
#include <blitz/array.h>

int main()
{
  blitz::Array<int, 1> intvec;
  blitz::Array<bool, 2> binmtx;
  blitz::Array<double, 3> dblarr;
  blitz::Array<float, 11> ftensor;
}
```
<!---src-->
<!---cmd-->
```
$ g++ example.cpp
$ ./a.out 
```
<!---cmd-->
<!---out-->
<!---out-->

- Initialisation (single value or comma-delimited list of values):
<!---src-->
```c++
#include <blitz/array.h>

int main()
{
  blitz::Array<double,2> a(2,2), b(4,4);
  a = 0;
  b = 1, 0, 0, 0,
      0, 1, 0, 0,
      0, 0, 1, 0,
      0, 0, 0, 1;
  std::cout << a << b;
}
```
<!---src-->
<!---cmd-->
```
$ g++ example.cpp
$ ./a.out
```
<!---cmd-->
<!---out-->
```
(0,1) x (0,1)
[ 0 0 
  0 0 ]
(0,3) x (0,3)
[ 1 0 0 0 
  0 1 0 0 
  0 0 1 0 
  0 0 0 1 ]
```
<!---out-->

- Tensor notation (using blitz::tensor namespace members requires linking with lblitz):
<!---src-->
```c++
#include <blitz/array.h>                                                    

int main()                                                                  
{                                                                           
  blitz::Array<float,2> psi(4,4);                                           
  {                                                                         
    using namespace blitz::tensor;                                          
    psi = sqrt(i*i + j*j);                                                  
  }                                                                         
  std::cout << psi;                                                         
}
```
<!---src-->
<!---cmd-->
```
$ g++ -lblitz test.cpp
$ ./a.out
```
<!---cmd-->
<!---out-->
```
(0,3) x (0,3)
[ 0 1 2 3 
  1 1.41421 2.23607 3.16228 
  2 2.23607 2.82843 3.60555 
  3 3.16228 3.60555 4.24264 ]
```
<!---out-->

- Partial evaluation / lack of temporary objects with loop-free array arithmetics:
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Arbitrary ordering including C-style and Fortran-style
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Boundary checks in debug mode
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->


- Multi-dimensional indexing/slicing with ints and Ranges
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Multi-dimensional indexing/slicing with single object (RectDomain) + rationale for overloading
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Operations on externally allocated memory (and dimension-ordering flexibility)
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Reference counting (optionally thread-safe)
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Array-expression-valued functions (incl. reference counting)
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Elemental functions
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Stencils
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Reductions, ternary-like operator
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Random Number Generators
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Vectorization
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Boost.MPI and Boost.serialization support: 
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->

- Tau profiler integration:
<!---src-->
```c++
```
<!---src-->
<!---cmd-->
```
```
<!---cmd-->
<!---out-->
```
```
<!---out-->