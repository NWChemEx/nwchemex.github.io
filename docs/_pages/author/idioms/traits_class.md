---
title: "Traits Class Idiom"
layout: single
permalink: /author/idioms/traits_class/
toc: true
toc_sticky: true
---

## What is the Traits Class Idiom?

A traits class is a class template which associates types, and sometimes
constants, with the type it is instantiated for. The primary template is
usually declared but not defined, and is specialized for each type it
describes. Code which needs to know something about a type `T` asks
`Traits<T>` for it, instead of asking `T` itself<!-- (Myers, 1995) -->.

The standard library uses traits classes throughout: `std::iterator_traits<I>`
gives the value, reference, and difference types of an iterator `I`, and
`std::char_traits<C>` gives the operations on a character type `C`. These let
generic code work with types, such as raw pointers, which can not have member
types of their own.

NWChemEx libraries also use the idiom to give each class one source of truth
for its member types. TensorWrapper specializes `tensorwrapper::types::
ClassTraits<T>`, and Chemist specializes `chemist::ChemistClassTraits<T>`, for
each of their classes `T`. A class declares its member types as aliases of
its specialization's types, and other classes refer to them through the
specialization.

## Why Use the Traits Class Idiom?

- **One source of truth.** Each type is spelled out once, in the
  specialization. Changing it, *e.g.*, from `double` to `float`, changes every
  class which uses it, with no other edits. Without traits, each class which
  uses the type spells it out, and a place that is missed still compiles, but
  with the old type.
- **Light headers.** A traits specialization only needs forward declarations
  of the classes it names. Classes which need each other's types include each
  other's traits headers, not each other's class headers, which avoids
  include cycles.
- **Types for types which can not have members.** Traits can describe types,
  such as built-in types and third-party classes, which can not be given
  member types.
- **Read-only variants.** Specializing for `T` and `const T` gives a
  read-only object its own reference and pointer types, while the two
  specializations share the types which do not differ.

The costs are a header per class for its specialization, and an indirection
when reading code: to learn a class's member types, one reads its traits
header. The benefit only holds if every use goes through the traits. A class
which spells out a type which its traits define will not change with them.

## Example

### C++

The primary template is declared, but not defined, so asking for the traits of
a class which has none is a compile error. Types used by a whole library go in
a base struct:

```cpp
// class_traits.hpp
#include <cstddef>
#include <string>

namespace mylib {

struct CommonTypes {
    using size_type   = std::size_t;
    using string_type = std::string;
};

template<typename T>
struct ClassTraits;  // specialized for each class of mylib

} // namespace mylib
```

Each class's specialization needs only forward declarations:

```cpp
// molecule_traits.hpp
#include "class_traits.hpp"
#include <vector>

namespace mylib {

class Atom;
class Molecule;

template<>
struct ClassTraits<Molecule> : public CommonTypes {
    using atom_type       = Atom;
    using atom_container  = std::vector<atom_type>;
    using coordinate_type = double;  // the one place to change it
};

} // namespace mylib
```

The class takes its member types from its traits:

```cpp
// molecule.hpp
#include "atom.hpp"
#include "molecule_traits.hpp"

namespace mylib {

class Molecule {
private:
    using traits_type = ClassTraits<Molecule>;

public:
    using size_type       = typename traits_type::size_type;
    using coordinate_type = typename traits_type::coordinate_type;

    size_type size() const { return m_atoms_.size(); }

private:
    typename traits_type::atom_container m_atoms_;
};

} // namespace mylib
```

Another class which needs `Molecule`'s coordinate type includes only
`molecule_traits.hpp`, and names the type as
`ClassTraits<Molecule>::coordinate_type`.

### Python

The traits class idiom does not apply to Python. Python variables have no
declared types to keep in step, so there is nothing to propagate. Type hints
can share a type alias, *e.g.*, `Coordinate = float` in one module, which
other modules import, but nothing checks that they use it.

<!--
## References

- N. C. Myers, "Traits: a new and useful template technique," *C++ Report*
  **7**(5) (1995).
- A. Alexandrescu, *Modern C++ Design: Generic Programming and Design
  Patterns Applied*, Addison-Wesley (2001), Section 2.10, "Type Traits."
-->
