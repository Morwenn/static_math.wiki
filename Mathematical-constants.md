```cpp
#include <static_math/constants.h>
```

`static_math` provides a few `constexpr` mathematical constants with `double` precision, mainly corresponding to the ones defined in a POSIX-compliant `<math.h>`. The constant provided mostly correspond to the ones that can't be created by the library's function.

*Important:* this module is not future-proof since it may change in the future. For example, some constants such as `M_2_SQRTPI` may come back to provide constants with enhanced precision. There are also plans to use variable templates instead of `double` constants. Moreover, the library case may change to `lower_case` for everything soon enough.

### POSIX-compliant constants

```cpp
/** e */
constexpr double E        = 2.71828182845904523540;

/** log2(e) */
constexpr double LOG2E    = 1.44269504088896340740;

/** log10(e) */
constexpr double LOG10E   = 0.43429448190325182765;

/** ln(2) */
constexpr double LN2      = 0.69314718055994530942;

/** ln(10) */
constexpr double LN10     = 2.30258509299404568402;

/** pi */
constexpr double PI       = 3.14159265358979323846;
```

### Other mathematical constants

```cpp
/** Golden ratio */
constexpr double PHI      = 1.61803398874989484820;
```