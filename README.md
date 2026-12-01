# C++ Module 07

C++ templates in **C++98** (42 Common Core).  
This module covers function templates, template overloading for `const` and non-`const` arrays, and class templates with dynamic memory management.

All exercises compile with `c++` using `-std=c++98 -Wall -Wextra -Werror`.

---

## Project Structure

```text
CPP-07/
├── en.subject .pdf
├── ex00/
│   ├── Makefile
│   ├── main.cpp
│   └── whatever.hpp
├── ex01/
│   ├── Makefile
│   ├── iter.hpp
│   └── main.cpp
└── ex02/
    ├── Array.hpp
    ├── Makefile
    └── main.cpp
```

---

## Exercises

### ex00: Start with a few functions

Implements three function templates in `whatever.hpp` that operate on any type supporting comparison operators:
- `swap(T &x, T &y)`: swaps the values of the two given parameters.
- `min(T x, T y)`: compares two values and returns the smallest one (returns the second one if they are equal).
- `max(T x, T y)`: compares two values and returns the greatest one (returns the second one if they are equal).

`main.cpp` tests `::swap`, `::min`, and `::max` with `int` and `std::string`.

**Build & Run:**
```bash
cd ex00
make
./whatever
```

---

### ex01: Iter

Implements the `iter` function template in `iter.hpp`, taking three parameters (`T *array` or `const T *array`, `const size_t len`, and a callable `Func f`) and applying `f` to every element of the array. Overloaded to support both non-`const` and `const` arrays.

`iter.hpp` also includes helper function templates (`increment`, `decrement`, `isPositive`), and `main.cpp` tests `::iter` on `int`, `const int`, `float`, `char`, and `std::string` arrays using both instantiated function templates and regular functions (`toupperChar`, `addPunctuation`).

**Build & Run:**
```bash
cd ex01
make
./iter
```

---

### ex02: Array

Implements the `Array<T>` class template in `Array.hpp` in Orthodox Canonical Form:
- `Array()`: creates an empty array (`_array = NULL`, `_size = 0`).
- `Array(unsigned int n)`: allocates `n` default-initialized elements using `new T[n]()` (or `NULL` if `n == 0`).
- Copy constructor and `operator=`: perform deep copies so modifying either array does not affect the other.
- `~Array()`: frees allocated memory with `delete[]`.
- `operator[](size_t i)` (non-`const` and `const`): provides element access and throws `std::out_of_range` when the index is out of bounds.
- `size() const`: returns the number of elements in the array.

`main.cpp` tests `Array<int>`, deep copying via copy constructor and assignment operator, `Array<std::string>`, out-of-bounds exception handling, `const Array<int>` access, and an empty `Array<double>`.

**Build & Run:**
```bash
cd ex02
make
./Array
```

---

## Makefile Targets

All exercises (`ex00`, `ex01`, and `ex02`) provide standard Makefile rules:
- `make` / `make all`: builds the executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).