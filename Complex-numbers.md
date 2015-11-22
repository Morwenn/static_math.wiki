```cpp
#include <static_math/complex.h>
```

This header implements [complex numbers](https://en.wikipedia.org/wiki/Complex_number) through the class templates `complex` and `imaginary`. `imaginary` is a mere wrapper around a value of another arithmetic type (public member data `value`) while `complex` is a simple structure wrapping a value of an arithmetic type and a value of the equivalent `imaginary` type (public member data `real` and `imag` to match the standard library names). It should offer a bit stronger typing than `std::complex`.

```cpp
template<typename T>
struct imaginary;

template<typename T>
struct complex;
```

### Arithmetic operators

```cpp
template<typename T>
constexpr auto operator+(imaginary<T> imag)
    -> imaginary<T>;
template<typename T>
constexpr auto operator-(imaginary<T> imag)
    -> imaginary<T>;

template<typename T>
constexpr auto operator+(complex<T> ratio)
    -> complex<T>;
template<typename T>
constexpr auto operator-(complex<T> ratio)
    -> complex<T>;

template<typename T, typename U>
constexpr auto operator+(imaginary<T> lhs, imaginary<U> rhs)
    -> imaginary<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator-(imaginary<T> lhs, imaginary<U> rhs)
    -> imaginary<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator*(imaginary<T> lhs, imaginary<U> rhs)
    -> std::common_type_t<T, U>;
template<typename T, typename U>
constexpr auto operator/(imaginary<T> lhs, imaginary<U> rhs)
    -> std::common_type_t<T, U>;

template<typename T, typename Number>
constexpr auto operator+(imaginary<T> lhs, Number rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator-(imaginary<T> lhs, Number rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator*(imaginary<T> lhs, Number rhs)
    -> imaginary<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator/(imaginary<T> lhs, Number rhs)
    -> imaginary<std::common_type_t<T, Number>>;

template<typename T, typename Number>
constexpr auto operator+(Number lhs, imaginary<T> rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator-(Number lhs, imaginary<T> rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator*(Number lhs, imaginary<T> rhs)
    -> imaginary<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator/(Number lhs, imaginary<T> rhs)
    -> imaginary<std::common_type_t<T, Number>>;

template<typename T, typename U>
constexpr auto operator+(complex<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator-(complex<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator*(complex<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator/(complex<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;

template<typename T, typename Number>
constexpr auto operator+(complex<T> lhs, Number rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator-(complex<T> lhs, Number rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator*(complex<T> lhs, Number rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator/(complex<T> lhs, Number rhs)
    -> complex<std::common_type_t<T, Number>>;

template<typename T, typename Number>
constexpr auto operator+(Number lhs, complex<T> rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator-(Number lhs, complex<T> rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator*(Number lhs, complex<T> rhs)
    -> complex<std::common_type_t<T, Number>>;
template<typename T, typename Number>
constexpr auto operator/(Number lhs, complex<T> rhs)
    -> complex<std::common_type_t<T, Number>>;

template<typename T, typename U>
constexpr auto operator+(complex<T> lhs, imaginary<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator-(complex<T> lhs, imaginary<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator*(complex<T> lhs, imaginary<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator/(complex<T> lhs, imaginary<U> rhs)
    -> complex<std::common_type_t<T, U>>;

template<typename T, typename U>
constexpr auto operator+(imaginary<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator-(imaginary<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator*(imaginary<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
template<typename T, typename U>
constexpr auto operator/(imaginary<T> lhs, complex<U> rhs)
    -> complex<std::common_type_t<T, U>>;
```

### Comparison operators

```cpp
template<typename T, typename U>
constexpr auto operator==(imaginary<T> lhs, imaginary<U> rhs)
    -> bool;
template<typename T, typename U>
constexpr auto operator!=(imaginary<T> lhs, imaginary<U> rhs)
    -> bool;

template<typename T, typename U>
constexpr auto operator==(complex<T> lhs, complex<U> rhs)
    -> bool;
template<typename T, typename U>
constexpr auto operator!=(complex<T> lhs, complex<U> rhs)
    -> bool;

template<typename T, typename Number>
constexpr auto operator==(complex<T> lhs, Number rhs)
    -> bool;
template<typename T, typename Number>
constexpr auto operator!=(complex<T> lhs, Number rhs)
    -> bool;

template<typename T, typename Number>
constexpr auto operator==(Number lhs, complex<T> rhs)
    -> bool;
template<typename T, typename Number>
constexpr auto operator!=(Number lhs, complex<T> rhs)
    -> bool;

template<typename T, typename U>
constexpr auto operator==(complex<T> lhs, imaginary<U> rhs)
    -> bool;
template<typename T, typename U>
constexpr auto operator!=(complex<T> lhs, imaginary<U> rhs)
    -> bool;

template<typename T, typename U>
constexpr auto operator==(imaginary<T> lhs, complex<U> rhs)
    -> bool;
template<typename T, typename U>
constexpr auto operator!=(imaginary<T> lhs, complex<U> rhs)
    -> bool;
```

### Mathematical functions

```cpp
template<typename T>
constexpr auto abs(complex<T> z)
    -> T;
```

Computes the magnitude of a complex number `z`.


```cpp
template<typename T>
constexpr auto norm(complex<T> z)
    -> T;
```

Computes the squared magnitude of a complex number `z`.

```cpp
template<typename T>
constexpr auto conj(complex<T> z)
    -> complex<T>;
```

Computes the [complex conjugate](https://en.wikipedia.org/wiki/Complex_conjugate) of `z` by reversing the sign of the imaginary part.

### User-defined literals

`static_math` provides user-defined literals for the types `imaginary` and `complex` when they are templated over standard integral or floating point types. To make them as usable as possible, they are defined in the inline namespace `complex_literals` in the inline namespace `smath::literals`.

```cpp
constexpr auto operator"" _if(long double n)
    -> imaginary<float>;

constexpr auto operator"" _i(long double n)
    -> imaginary<double>;

constexpr auto operator"" _il(long double n)
    -> imaginary<long double>;

constexpr auto operator"" _i(unsigned long long n)
    -> imaginary<int>;

constexpr auto operator"" _il(unsigned long long n)
    -> imaginary<long>;

constexpr auto operator"" _ill(unsigned long long n)
    -> imaginary<long long>;

constexpr auto operator"" _ui(unsigned long long n)
    -> imaginary<unsigned>;

constexpr auto operator"" _uil(unsigned long long n)
    -> imaginary<unsigned long>;

constexpr auto operator"" _uill(unsigned long long n)
    -> imaginary<unsigned long long>;
```