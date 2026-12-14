---
title: "You Aren't Gonna Need It (YAGNI)"
layout: single
permalink: /author/principles/yagni/
toc: true
toc_sticky: true
---

## What is YAGNI?

"You aren't gonna need it" (YAGNI) says: do not add a capability until it is
actually needed, even if you expect to need it later<!-- (Beck, 1999;
Jeffries et al., 2000) -->. A capability that is added because it might be
needed is called *presumptive*. YAGNI comes from Extreme Programming, but it
applies to any design.

YAGNI covers more than features. It also covers the requirements a design
places on the code that uses it, *e.g.*, an operation a type must support
before it can be passed in, or an argument every caller must provide. A
requirement that nothing uses limits what users can do, and gives them
nothing in return.

## Why Follow YAGNI?

A presumptive capability has costs even if it is never used
<!-- (Fowler,2015) -->:

- **Cost of building.** Time spent designing, writing, testing, and
  documenting it is not spent on what is needed now.
- **Cost of carrying.** Every later change has to keep it working, and every
  reader has to understand it. It also limits users, if it places
  requirements on them.
- **Cost of repairing.** When the need does arrive, it is rarely what was
  presumed, so the capability has to be changed anyway, or worked around.

Most presumptive capabilities are never needed, so for most of them these
costs buy nothing. A capability added when it is needed is designed for a
real use, by someone who knows what that use is.

## How NWChemEx Applies YAGNI

- **Name the user.** A capability should have a current user: code that
  calls it, or a design that needs it. "Someone might want it" is not a user.
- **Drop what has no user when redesigning.** When a design replaces an
  older one, a feature of the older design that nothing uses is not carried
  over. The design document says that the feature was dropped, and why, so
  that it is not re-added by accident.
- **Requirements count too.** A design should not require of its users, or of
  the types they pass in, anything that it does not use.
- **Leave room.** If a capability is expected later, the design document
  says so, and the design must not prevent it from being added. Not building
  something now is different from making it hard to build later.

YAGNI does **not** mean:

- **Skipping work that makes code easy to change.** Refactoring, tests,
  documentation, and clear interfaces are what make it cheap to add a
  capability once it is needed. YAGNI is about capabilities, not code
  quality.
- **Ignoring known requirements.** A requirement that applies to all of the
  code, *e.g.*, that everything usable from C++ is also usable from Python, is
  not presumptive. Neither is a capability that a planned, scheduled piece of
  work needs.
- **Never designing ahead.** Thinking about the future is how one decides what
  room to leave. YAGNI only says not to build for it yet.

## Example

PluginPlay's first design documented that every value held by its
type-erased value class must support `operator<`, *i.e.*, be orderable.
Nothing ever compared two values that way. The second design drops the
requirement.

### C++

In the [type erasure idiom](../idioms/type_erasure.md), each operation the
holder supports is a virtual function of the concept, and the model
implements it with the held type's operation. Since virtual functions of a
class template are instantiated with the class, every type that is held must
support every operation, whether or not the operation is ever called.

```cpp
#include <complex>
#include <memory>
#include <utility>

class AnyValue {
public:
    template<typename T>
    explicit AnyValue(T value) :
      m_p_(std::make_shared<Model<T>>(std::move(value))) {}

    bool operator==(const AnyValue& rhs) const {
        return m_p_->equal(*rhs.m_p_);
    }

private:
    struct Concept {
        virtual ~Concept() = default;
        virtual bool equal(const Concept& rhs) const = 0;
    };

    template<typename T>
    struct Model : Concept {
        explicit Model(T v) : value(std::move(v)) {}
        bool equal(const Concept& rhs) const override {
            auto* p = dynamic_cast<const Model*>(&rhs);
            return p != nullptr && value == p->value;
        }
        T value;
    };

    std::shared_ptr<const Concept> m_p_;
};

// Usage:
// AnyValue a(std::complex<double>(1.0, 2.0));
```

`std::complex<double>` has `operator==` but not `operator<`. Adding a
presumptive `operator<` to `AnyValue`, *i.e.*, a pure virtual `less` to
`Concept` and its implementation, `value < p->value`, to `Model`, means the
usage above no longer compiles, even if no code ever compares two
`AnyValue` objects with `<`. Adding `operator<` when something needs it would
cost no more than adding it now, and only then would it be known whether
values that can not be ordered must still be held.

### Python

Python checks that an operation exists only when it is called, so an unused
operation places no requirement on the held type. Presumptive capabilities
still have the costs of building and carrying. A common form is an option
that no caller uses:

```python
def read_basis_set(name, file_format="nwchem", cache_dir=None):
    """Every caller reads the NWChem format and none caches, but both options
    must still be documented, tested, and kept working."""
    ...
```

Following YAGNI, the function has only what its callers use, and an option is
added once a caller needs it:

```python
def read_basis_set(name):
    """Reads the NWChem format."""
    ...
```

<!--
## References

- K. Beck, *Extreme Programming Explained: Embrace Change*, Addison-Wesley,
  1999.
- R. Jeffries, A. Anderson, and C. Hendrickson, *Extreme Programming
  Installed*, Addison-Wesley, 2000.
- M. Fowler, "Yagni," 2015, <https://martinfowler.com/bliki/Yagni.html>.
-->
