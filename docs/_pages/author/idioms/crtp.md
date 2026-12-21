---
title: "Curiously Recurring Template Pattern (CRTP)"
layout: single
permalink: /author/idioms/crtp/
toc: true
toc_sticky: true
---

## What is the CRTP?

In the curiously recurring template pattern (CRTP), a class derives from a
class template instantiated with the derived class itself:

```cpp
template<typename DerivedType>
class Base { /* ... */ };

class Derived : public Base<Derived> { /* ... */ };
```

Inside `Base<DerivedType>`, the derived class is known at compile time. The
base can therefore call the derived class's functions, use its types, and
return objects of it, by casting `*this` to `DerivedType&`. No virtual
functions are involved: which function is called is decided by the compiler,
not at run time. For this reason the idiom is also called *static
polymorphism*<!-- (Coplien, 1995) -->.

Despite its name, the CRTP is an idiom, not a design pattern: it is how one
writes a class in C++, not a way for several classes to work together.

## Why Use the CRTP?

The CRTP lets a base class implement functionality once, in terms of
functions that each derived class provides. A virtual function can do the
same, and is usually the simpler choice. The CRTP is used when virtual
functions can not do the job, or cost too much:

- **The types differ for each derived class.** A virtual function has one
  signature for all derived classes. Through the CRTP, the base's functions can
  take and return the derived class, or types which depend on it, *e.g.*, a
  `std::tuple` whose types are chosen by the derived class.
- **Static functions and data.** Virtual functions need an object. CRTP
  functions can be static, and each derived class gets its own base class,
  and thus its own copy of the base's static variables.
- **No run-time cost.** The calls can be inlined, and the objects do not need
  a pointer to a virtual function table. This matters for small functions
  which are called often, *e.g.*, element access in a tensor expression.

The costs are:

- **No common base class.** `Base<A>` and `Base<B>` are unrelated types, so
  objects of `A` and `B` can not be held in one container, or passed to one
  function, through the base. If this is needed, the CRTP base can itself
  derive from a non-template base class, or the objects can be held through
  [type erasure](type_erasure.md).
- **Code in headers.** The base is a template, so its code is in headers, and
  is compiled again for each derived class.
- **Mistakes the compiler does not catch.** Deriving `B` from `Base<A>`
  compiles, and casts a `B` to an `A`. Making the base's constructor private,
  and the derived class a friend, turns this into a compile error (see the
  example). Like a virtual function, a derived class's function can not be
  called from the base's constructor, since the derived class is not
  constructed yet.

## Example

### C++

A version number needs all six comparison operators, but the other five follow
from `==` and `<`. A CRTP base writes them once for every class which defines
`==` and `<`:

```cpp
template<typename DerivedType>
class Comparable {
public:
    bool operator!=(const DerivedType& rhs) const {
        return !(derived_() == rhs);
    }
    bool operator>(const DerivedType& rhs) const { return rhs < derived_(); }
    bool operator<=(const DerivedType& rhs) const {
        return !(rhs < derived_());
    }
    bool operator>=(const DerivedType& rhs) const {
        return !(derived_() < rhs);
    }

private:
    // Only DerivedType can make a Comparable<DerivedType>, so deriving a
    // class from Comparable<SomeOtherClass> is a compile error.
    Comparable() = default;
    friend DerivedType;

    const DerivedType& derived_() const {
        return static_cast<const DerivedType&>(*this);
    }
};

class Version : public Comparable<Version> {
public:
    Version(int major, int minor) : m_major_(major), m_minor_(minor) {}

    bool operator==(const Version& rhs) const {
        return m_major_ == rhs.m_major_ && m_minor_ == rhs.m_minor_;
    }
    bool operator<(const Version& rhs) const {
        if(m_major_ != rhs.m_major_) return m_major_ < rhs.m_major_;
        return m_minor_ < rhs.m_minor_;
    }

private:
    int m_major_;
    int m_minor_;
};

// Version(1, 2) >= Version(1, 0) is true, and uses Comparable's operator>=
```

The operators take a `const DerivedType&`, which a virtual function could not
do. (C++20 can generate these operators from `operator<=>`, so new code that
may use C++20 does not need `Comparable`.)

The second use is a base class with static functions that call the derived
class. PluginPlay's `PropertyType` uses it this way: the derived class
declares its fields, and the base makes them once and wraps arguments with
them. Since every derived class has different fields, the return type of
`inputs` differs for each derived class, which a virtual function can not do:

```cpp
template<typename DerivedType>
class PropertyType {
public:
    static const auto& inputs() {
        // One variable for each DerivedType, made on first use
        static const auto rv = DerivedType{}.inputs_();
        return rv;
    }
};

class TotalEnergy : public PropertyType<TotalEnergy> {
public:
    auto inputs_() const; // declares the fields
};
```

### Python

The CRTP does not apply to Python. All Python methods are looked up at run time,
so a base class can call methods which only its derived classes define,
without knowing them. Python's standard library provides the `Comparable`
example as a decorator, which fills in the missing comparisons from `__eq__`
and one ordering method:

```python
import functools


@functools.total_ordering
class Version:
    def __init__(self, major, minor):
        self.major = major
        self.minor = minor

    def __eq__(self, rhs):
        return (self.major, self.minor) == (rhs.major, rhs.minor)

    def __lt__(self, rhs):
        return (self.major, self.minor) < (rhs.major, rhs.minor)
```

<!--
## References

- J. O. Coplien, "Curiously Recurring Template Patterns," *C++ Report*
  **7**(2), 24–27 (1995).
- J. J. Barton and L. R. Nackman, *Scientific and Engineering C++: An
  Introduction with Advanced Techniques and Examples*, Addison-Wesley (1994).
-->
