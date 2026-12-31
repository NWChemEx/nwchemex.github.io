---
title: "Strong Type Idiom"
layout: single
permalink: /author/idioms/strong_type/
toc: true
toc_sticky: true
---

## What is the Strong Type Idiom?

A strong type wraps an existing type in a new, distinct type, so that values
which have the same representation, but mean different things, can not be
mixed up. A distance and a time may both be stored as a `double`, but a
function which takes a `Meters` and a `Seconds` can not be called with the two
swapped. The idiom is also called a *strong typedef*, because a plain
`typedef` (or `using` alias) only gives a type another name, and the compiler
treats the two names as the same type.

The new type is often made by a class template with a *tag* parameter, which
is used only to tell the types apart, *e.g.*, `StrongType<double, MetersTag>`
and `StrongType<double, SecondsTag>`. Such a parameter, which does not change
the data of the type, is called a *phantom type*
<!-- (Leijen and Meijer, 1999) -->.

A strong type's constructor may also check a condition on the value, *e.g.*,
that a probability is between 0 and 1. Every object of the type then meets the
condition, so code which takes the type never has to check it again.

## Why Use the Strong Type Idiom?

- **Mistakes become compile errors.** Passing a value with the wrong meaning,
  or arguments in the wrong order, does not compile, instead of giving a wrong
  result at run time<!-- (C++ Core Guidelines, I.4) -->.
- **Interfaces document themselves.** A parameter of type `Seconds` says what
  it expects, where a `double` needs a comment.
- **Checks are made once.** A strong type which checks its value in its
  constructor moves the check to where the value is made. Every function which
  takes the type can rely on it.

The costs are a new type per meaning, and the operations of the wrapped type,
*e.g.*, arithmetic, which have to be written again for the strong type if they
are needed. The constructor is usually `explicit`: an implicit constructor
would let the compiler convert a plain value to the strong type, which is the
mistake the idiom is meant to prevent. An implicit constructor is reasonable
only when the constructor checks the value, so that a wrong value is still
caught, at run time instead of at compile time.

## Example

### C++

```cpp
#include <stdexcept>
#include <utility>

template<typename T, typename Tag>
class StrongType {
public:
    explicit StrongType(T value) : m_value_(std::move(value)) {}
    const T& get() const noexcept { return m_value_; }

private:
    T m_value_;
};

using Meters  = StrongType<double, struct MetersTag>;
using Seconds = StrongType<double, struct SecondsTag>;

double speed(Meters distance, Seconds time) {
    return distance.get() / time.get();
}

// speed(Seconds(2.0), Meters(10.0)); // compile error: arguments swapped
// speed(10.0, 2.0);                  // compile error: constructors are explicit

class Probability {
public:
    explicit Probability(double p) : m_p_(p) {
        if(p < 0.0 || p > 1.0) throw std::out_of_range("not a probability");
    }
    double get() const noexcept { return m_p_; }

private:
    double m_p_;
};

// Takes a Probability, so it never has to check its argument
double complement(Probability p) { return 1.0 - p.get(); }
```

`MetersTag` and `SecondsTag` are only declared, never defined: they exist only
to make `Meters` and `Seconds` different types.

### Python

Python checks types only when a type checker, *e.g.*, mypy, is run on the
code. `typing.NewType` makes a strong type for the type checker, which costs
nothing at run time, since `Meters(10.0)` is just the `float`. A strong type
which checks its value is an ordinary class.

```python
from typing import NewType

Meters = NewType("Meters", float)
Seconds = NewType("Seconds", float)


def speed(distance: Meters, time: Seconds) -> float:
    return distance / time


class Probability:
    def __init__(self, p: float):
        if not 0.0 <= p <= 1.0:
            raise ValueError("not a probability")
        self.value = p


def complement(p: Probability) -> float:
    return 1.0 - p.value
```

<!--
## References

- B. Stroustrup and H. Sutter (eds.), *C++ Core Guidelines*, rule I.4: "Make
  interfaces precisely and strongly typed."
  https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines
- J. Boccara, "Strong types for strong interfaces," *Fluent C++* (2016).
- D. Leijen and E. Meijer, "Domain Specific Embedded Compilers," in
  *Proceedings of the 2nd USENIX Conference on Domain-Specific Languages*
  (1999).
-->
