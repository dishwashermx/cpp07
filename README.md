# C++ Module 07 – Templates

This module introduces **function templates** and **class templates** in C++.
You'll write generic code that works with any type, handle exceptions with bounds-checked arrays,
and understand one of the most powerful C++ features: **templates**.

---

## 🔧 Compilation

All code should be compiled using:

```bash
c++ -Wall -Wextra -Werror -std=c++98
```

---

## 📁 Exercise Overview

### ex00 – Start with a Few Functions

Implement the following **function templates**:

- `swap(T &a, T &b)`: Swaps two values.
- `min(const T &a, const T &b)`: Returns the smaller value (return `b` if equal).
- `max(const T &a, const T &b)`: Returns the larger value (return `b` if equal).

✅ Must work with any type (`int`, `string`, etc.)

---

### ex01 – Iter

Implement a function template:

```cpp
template<typename T>
void iter(T* array, size_t length, void (*func)(T&));
```

- Applies the function `func` to each element in `array`
- Works with any type (`int`, `char`, `std::string`, etc.)
- Test it using functions like `print`, `multiply`, `capitalize`, etc.

---

### ex02 – Array

Create a **class template** `Array<T>` that behaves like a simplified std::vector:

**Requirements:**

- `Array()`: creates an empty array
- `Array(unsigned int n)`: allocates `n` elements initialized by default
- Deep copy support (copy constructor and `operator=`)
- Subscript operator `[]` to access elements
  - Must throw `std::exception` on out-of-bound access
- `size() const`: returns the number of elements

❗ Use `new[]` (no `std::vector` or STL containers!)

---

## 📌 Rules and Constraints

- Use C++98 standard only
- No STL containers or `<algorithm>` allowed
- You may use the standard library (except malloc/free/printf)
- Templates must be defined in `.hpp` files
- Memory leaks are forbidden
- Orthodox Canonical Form required (constructors, destructor, assignment operator)

---

## 📚 Resources

- [Templates (cppreference)](https://en.cppreference.com/w/cpp/language/templates)
- [Function templates vs class templates](https://www.geeksforgeeks.org/templates-cpp/)
- `std::exception` handling
- Memory allocation with `new[]` and `delete[]`

---

> “By Odin, by Thor! Use your brain.” – 42

