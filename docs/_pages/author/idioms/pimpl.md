---
title: "Pointer to Implementation (PIMPL) Idiom"
layout: single
permalink: /author/idioms/pimpl/
toc: true
toc_sticky: true
---

## What is the PIMPL Idiom?

In the pointer to implementation (PIMPL) idiom, a class keeps its data
members in a separate *implementation* class, and holds only a pointer to it.
The header declares the implementation class but does not define it, so
neither the implementation's members nor the headers they need are visible to
code that includes the header. The source file defines the implementation
class, and the public class's member functions do their work through the
pointer. The idiom is also called a
*compilation firewall*<!-- (Sutter, 2000) -->, and is a form of what Lakos
calls *insulation*<!-- (Lakos, 1996) -->.

PIMPL is the C++ form of the Bridge design
pattern<!-- (Gamma et al., 1994) -->, which separates an abstraction from
its implementation so that the two can vary independently. In the most common
form of PIMPL there is only one implementation, so only the first half of
Bridge is used. When the implementation class is polymorphic, and the public
class can hold any of several implementations, PIMPL is Bridge in full.

## Why Use the PIMPL Idiom?

PIMPL is worth its costs (see below) when at least one of these is true:

- **The class must hide types.** The implementation needs types, often of a
  third-party library, which users of the class should not see, or whose
  headers should not be required to compile against the class. *E.g.*, a
  class which stores data in a database can keep the database's types out of
  its header, so the database becomes a private dependency.
- **The state can be stored in more than one way.** The public class holds a
  pointer to a polymorphic implementation, so the same interface can be backed
  by, *e.g.*, an in-memory store or an on-disk store, chosen at run time.
- **The class's layout must not change.** The public class holds only a
  pointer, so its size and layout do not change when data members are added
  to or removed from the implementation. Code compiled against an older
  version keeps working without being recompiled. This matters for classes
  whose objects cross the boundary between separately built binaries, *e.g.*,
  between libraries distributed as Python wheels. It does not protect against
  changes to virtual functions or inline functions.
- **Compile times matter.** Changing the implementation recompiles only its
  source file, not every file which includes the header. This is rarely
  enough on its own; a header which includes less is often enough.

The idiom has costs:

- **A heap allocation per object**, and an indirection on every access to
  the data. Small objects which are made often, or kept in containers, pay
  for this the most.
- **Boilerplate.** Every member function is written twice, once to forward
  and once to do the work, or reaches through the pointer. The copy
  constructor, copy assignment, and the destructor must be written by hand,
  in the source file (see [Example](#example)).
- **A null state.** A moved-from object has no implementation. Every member
  function must either check for it, or make a non-null implementation a
  precondition. Default construction is often given the same null state, to
  avoid an allocation.
- **No inlining.** Member functions defined in the source file can not be
  inlined into callers, unless link-time optimization is used.
- **Templates can not be hidden.** A class template's implementation must be
  visible wherever it is instantiated, so PIMPL hides nothing for it.
- **Harder access across classes.** Classes which need each other's
  internals must reach through each other's implementations, which tends to
  add `friend` declarations of implementation classes.

## When to Use the PIMPL Idiom

Use PIMPL when you can name the reason from the list above that applies to
the class. If none applies, write an ordinary class with private data
members. In particular:

- Do **not** use PIMPL because the class "might" need it later. A class's
  data members are already private, so switching to PIMPL later changes
  neither the class's interface nor the code which uses it. It only requires
  recompiling that code. Delaying the decision costs nothing, while making it
  early pays the costs above in every class which never needed it (see
  [YAGNI](../principles/yagni.md)).
- Do **not** use PIMPL to hide types which already appear in the class's
  interface, or in other public headers of the same library. There is nothing
  left to hide.
- Do **not** use PIMPL as a substitute for type erasure. A class which holds
  a value of any type, *e.g.*, `std::any` or `std::function`, also holds a
  pointer to a polymorphic object, but its purpose is to accept many types,
  not to hide its own state. Design it with
  [type erasure](type_erasure.md).

PluginPlay's first design is an example of using PIMPL too early. Classes
such as `ModuleInput` and `ModuleResult` held their data in
`ModuleInputPIMPL` and `ModuleResultPIMPL`. The members of
`ModuleInputPIMPL`, an `any`, an optional description, the input's type, its
checks, and two flags, are standard library types or types that PluginPlay's
public headers already expose, and so are those of `ModuleResultPIMPL`. The
PIMPL hides nothing. Most of the public classes'
member functions forward to the implementation, the implementation copies
itself member by member, and the public class's copy, move, and destruction
are written by hand. Plain classes would have the same interface with none of
that code.

## Example

### C++

The header declares the implementation but does not define it:

```cpp
// database_store.hpp
#include <memory>
#include <string>

class DatabaseStore {
public:
    explicit DatabaseStore(std::string path);

    // unique_ptr is move-only, so a copyable class writes its copies itself.
    // The implementation is incomplete here, so these must all be defined in
    // the source file, including the defaulted ones.
    DatabaseStore(const DatabaseStore& other);
    DatabaseStore(DatabaseStore&& other) noexcept;
    DatabaseStore& operator=(const DatabaseStore& rhs);
    DatabaseStore& operator=(DatabaseStore&& rhs) noexcept;
    ~DatabaseStore() noexcept;

    void insert(const std::string& key, const std::string& value);
    std::string at(const std::string& key) const;

private:
    struct Impl;  // defined in database_store.cpp
    std::unique_ptr<Impl> m_pimpl_;
};
```

The source file is the only file which includes the database's headers:

```cpp
// database_store.cpp
#include "database_store.hpp"
#include <some_database/connection.hpp>  // never seen by users

struct DatabaseStore::Impl {
    some_database::Connection connection;
};

DatabaseStore::DatabaseStore(std::string path) :
  m_pimpl_(std::make_unique<Impl>(Impl{some_database::Connection(path)})) {}

DatabaseStore::DatabaseStore(const DatabaseStore& other) :
  m_pimpl_(other.m_pimpl_ ? std::make_unique<Impl>(*other.m_pimpl_) :
                            nullptr) {}

DatabaseStore::DatabaseStore(DatabaseStore&& other) noexcept = default;

DatabaseStore& DatabaseStore::operator=(const DatabaseStore& rhs) {
    if(this != &rhs) DatabaseStore(rhs).m_pimpl_.swap(m_pimpl_);
    return *this;
}

DatabaseStore& DatabaseStore::operator=(DatabaseStore&& rhs) noexcept =
  default;

DatabaseStore::~DatabaseStore() noexcept = default;

void DatabaseStore::insert(const std::string& key, const std::string& value) {
    m_pimpl_->connection.put(key, value);
}

std::string DatabaseStore::at(const std::string& key) const {
    return m_pimpl_->connection.get(key);
}
```

The destructor and the move operations are defaulted, but in the source file:
`std::unique_ptr<Impl>` can only delete an `Impl` where `Impl` is complete.
Defaulting them in the header is a common compile error. After a move,
`other.m_pimpl_` is null, so `insert` and `at` require that the object was
not moved from.

For comparison, if `DatabaseStore` stored its data in a
`std::map<std::string, std::string>`, there would be nothing to hide. The
ordinary class, with the map as a private member, would need none of the
special member functions above.

### Python

PIMPL does not apply to Python. A Python module has no header, a class's
attributes can be changed without recompiling anything, and there is no
binary layout for callers to depend on. A Python class which wants to
separate its interface from its state can hold the state in another object,
but that is composition, not a compilation firewall. C++ classes which use
PIMPL look the same to Python through pybind11, which binds only the public
class.

<!--
## References

- H. Sutter, *Exceptional C++: 47 Engineering Puzzles, Programming Problems,
  and Solutions*, Addison-Wesley (2000), Items 26–30, "Compiler Firewalls
  and the Pimpl Idiom."
- H. Sutter, "GotW #100: Compilation Firewalls" (2011). Available at
  <https://herbsutter.com/gotw/_100/>.
- J. Lakos, *Large-Scale C++ Software Design*, Addison-Wesley (1996),
  Chapter 6, "Insulation."
- E. Gamma, R. Helm, R. Johnson, and J. Vlissides, *Design Patterns: Elements
  of Reusable Object-Oriented Software*, Addison-Wesley (1994), "Bridge."
-->
