---
title: "Type Erasure Idiom"
layout: single
permalink: /author/idioms/type_erasure/
toc: true
toc_sticky: true
---

## What is the Type Erasure Idiom?

In the type erasure idiom, a class which is not a template holds an object of
any type which meets some requirements, and lets its users call the
operations those requirements name. The type of the held object is "erased":
it is not part of the holder's type, so holders of different types have the
same type, and can be stored, passed, and returned alike. The standard
library's `std::function`, which holds anything callable, and `std::any`,
which holds anything copyable, are type erasure<!-- (Becker, 2007) -->.

The usual implementation has three parts<!-- (Parent, 2013) -->:

- the **holder**, the class users see, which holds a pointer to a concept;
- the **concept**, an abstract base class with one pure virtual function for
  each operation the holder supports; and
- the **model**, a class template derived from the concept, which stores the
  object and implements each virtual function by calling the object's
  operation.

The holder's constructor is a template. It knows the object's type, makes
the model for that type, and keeps only a pointer to the concept. From then
on, every operation is a virtual call, and the type is known only inside the
model.

## Why Use the Type Erasure Idiom?

- **The types are not known when the holder is compiled.** A library which
  stores or passes values on behalf of other libraries can not list their
  types. *E.g.*, PluginPlay passes a module's inputs and results between
  modules from different plugins, whose types PluginPlay never sees.
- **The types need no common base class.** Unlike inheritance, type erasure
  works with types which were written without knowing about the holder,
  including built-in types, standard library types, and third-party types.
  The requirements are met by having the operations, not by deriving from a
  base.
- **The holder is not a template.** Code which uses the holder, and its
  interface, do not depend on the held type. The holder can cross the
  boundary between separately compiled libraries, be stored in a container
  with holders of other types, and be used from code which is not a
  template.
- **Value semantics.** Unlike a pointer to a base class, a holder can be
  copied, compared, and destroyed like a value, if the concept supports
  those operations.

The idiom has costs:

- **A heap allocation per object**, unless the holder stores small objects
  inside itself (the *small buffer optimization*), and a virtual call per
  operation.
- **Only the concept's operations are available.** Anything else needs the
  object back as its own type, which takes a checked cast at run time, *e.g.*,
  `std::any_cast`. That check uses run-time type information, which has its
  own problems across shared libraries.
- **Errors appear late.** A type which lacks an operation the concept needs
  is only found out when the model for that type is instantiated, and the
  compiler's message points into the model, not at the caller.
- **Boilerplate.** Each operation is written three times: in the holder, in
  the concept, and in the model.

## When to Use the Type Erasure Idiom

Use type erasure when a class must hold, or pass on, objects whose types it
can not know, and which do not share a base class. When every type is known,
a `std::variant` is simpler. When every type is written for the purpose, an
ordinary base class may be.

- Do **not** confuse type erasure with [PIMPL](pimpl.md). Both hold a pointer
  to a polymorphic object, but PIMPL hides one class's own state, while type
  erasure accepts objects of many types.
- Decide how copies work. A copy can clone the model, through a virtual
  `clone` in the concept, or share it, *e.g.*, through a `std::shared_ptr`
  and the [copy-on-write idiom](copy_on_write.md), if the held object is
  large or rarely changed.

## Example

### C++

`Printable` holds an object of any type which can be copied and printed with
`operator<<`:

```cpp
#include <memory>
#include <ostream>
#include <utility>

class Printable {
public:
    // The copy and move constructors below are not templates, so they are
    // chosen over this constructor when a Printable is copied or moved.
    template<typename T>
    Printable(T value) :
      m_holder_(std::make_unique<Model<T>>(std::move(value))) {}

    Printable(const Printable& other) : m_holder_(other.m_holder_->clone()) {}
    Printable(Printable&& other) noexcept = default;

    Printable& operator=(Printable rhs) noexcept {
        m_holder_.swap(rhs.m_holder_);
        return *this;
    }

    friend std::ostream& operator<<(std::ostream& os, const Printable& p) {
        return p.m_holder_->print(os);
    }

private:
    // The concept: one pure virtual function per operation
    struct Concept {
        virtual ~Concept() = default;
        virtual std::unique_ptr<Concept> clone() const        = 0;
        virtual std::ostream& print(std::ostream& os) const = 0;
    };

    // The model: stores a T and implements the operations with it
    template<typename T>
    struct Model : Concept {
        explicit Model(T v) : value(std::move(v)) {}

        std::unique_ptr<Concept> clone() const override {
            return std::make_unique<Model>(*this);
        }
        std::ostream& print(std::ostream& os) const override {
            return os << value;
        }

        T value;
    };

    std::unique_ptr<Concept> m_holder_;
};
```

Objects of unrelated types can then be stored and used alike:

```cpp
#include <iostream>
#include <string>
#include <vector>

int main() {
    std::vector<Printable> values{1, std::string("two"), 3.0};
    for(const auto& value : values) std::cout << value << '\n';
}
```

Neither `int`, `std::string`, nor `double` knows about `Printable`. A type
without `operator<<` is rejected when `Model<T>::print` is compiled, *i.e.*,
where `Printable` is constructed from it.

### Python

Type erasure does not apply to Python. Every Python variable can refer to an
object of any type, and calling an operation on an object which lacks it
raises an error at run time. A function which needs only `print` accepts any
object which can be printed, without a holder. The idiom matters for Python
only through C++: pybind11's `pybind11::object` is a type-erased holder of
any Python object, and a C++ class which erases types must convert held
objects to Python objects, and back, in its bindings.

<!--
## References

- T. Becker, "On the Tension Between Object-Oriented and Generic Programming
  in C++ and What Type Erasure Can Do About It," *Artima Developer* (2007).
  Available at <https://www.artima.com/articles/on-the-tension-between-object-oriented-and-generic-programming-in-c>.
- S. Parent, "Inheritance Is the Base Class of Evil," GoingNative 2013.
- K. Iglberger, *C++ Software Design: Design Principles and Patterns for
  High-Quality Software*, O'Reilly (2022), Chapter 8, "The Type Erasure
  Design Pattern."
-->
