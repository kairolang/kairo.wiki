
# Value Categories

Every expression has a type and a **value category**. The type says what the value is. The category says where it lives and what may be done to it: whether it can be assigned to, whether its address can be taken, and whether a move takes it out of somewhere.

Kairo has three categories:

| Category | In one line |
|---|---|
| **Place** | The expression names storage that exists before and after it. |
| **Temporary** | The expression makes a fresh value that has no name and no storage of its own. |
| **Consumed value** | The expression hands over what a place holds; the place is left moved-from. |

The names follow the old split between a *location* and the *value* kept in it (Strachey, Landin). A place is a location. A temporary is a bare value. A consumed value is a value that was just taken from a location under the rule that a move-only value is used at most once (the affine rule on [Moves](https://www.kairolang.org/docs/language/moves/)). Two more ideas cross these categories and are not categories themselves: a place is **mutable** or **const**, and a place is **live** or **moved-from**.

---

## Place

A place is an expression that denotes a location with an identity. You can ask where it is, so you can take its address, write to it when it is mutable, and read it any number of times.

These expressions are places:

- a variable, a parameter, and `self`;
- a field reached through `.` from a place, and any field reached through `->`;
- `*p`, the pointee of a pointer;
- an element `a[i]` of an array, a vector or a map, and an element of a slice;
- a static field named through its type;
- `unwrap!(x)` when `x` is a place;
- a parenthesized place;
- a call of an imported C++ function that returns `T&` or `const T&`.

```kairo
struct P { pub var x: i32 }

fn bump(@inout n: i32) { n += 1 }

fn main() {
    var a = 1
    a = 2                  // write to a place
    bump(&a)               // an @inout argument is a place
    var *pa = &a           // address-of a place
    *pa = 3                // *pa is a place too
    var v: [i32] = [1, 2, 3]
    v[0] = 9               // an element is a place
    var *pe = &v[1]
    var p = P{x: 1}
    p.x = 4                // a field of a place is a place
}
```

A lane `v[i]` of a [lane vector](https://www.kairolang.org/docs/language/lane-vectors/) is the one place with no address: it can be read and, in a mutable vector, written, but `&v[i]` is an error ([SC420E](https://www.kairolang.org/docs/language/diagnostics/#sc420e-a-lane-of-a-vector-has-no-address)).

### Const places

A place is const when its type is const or when its root is: a `const` binding or parameter, `const self`, a field or element reached from a const object (at any depth), or the pointee of a `*const T`. A const place can be read and copied. It cannot be written, it cannot be an `@inout` argument, and its address is a `*const T`.

```kairo
fn main() {
    const c = 1
    var *pc = &c           // a *const i32
    var k = c              // reading is fine
}
```

```kairo
fn main() {
    const c = 1
    c = 2                  // compile error: cannot assign to 'c': it is const
}
```

A const place is never moved from. Passing one to a `@move` parameter is [SC301E](https://www.kairolang.org/docs/language/diagnostics/#sc301e-a-const-argument-to-a-move-parameter), and a transfer that would need to move out of one, for a type that cannot be copied, is [SC182E](https://www.kairolang.org/docs/language/diagnostics/#sc182e-a-value-that-cannot-be-copied-or-moved-out).

### Live and moved-from

A place holds a value, or it is **moved-from** after a move took the value out. A moved-from place is still a place, but any use of it is a compile error ([SC052E](https://www.kairolang.org/docs/language/diagnostics/#sc052e-a-value-is-used-after-being-moved)) until it is assigned a whole new value. See [Moves](https://www.kairolang.org/docs/language/moves/).

### Places reached through a pointer

A place reached through a pointer or a reference (`*p`, `p->f`, a subscript of a pointer) belongs to the object it is part of. It can be read, written and addressed like any place, but a move-only value cannot be moved out of it by a plain transfer: that would leave the object moved-from for every other reader ([SC373E](https://www.kairolang.org/docs/language/diagnostics/#sc373e-a-move-out-through-a-pointer-or-a-reference)). A local, a by-value parameter, and their parts can be moved from.

---

## Temporary

A temporary is a value with no location. Nothing else can name it, so there is nothing to assign to and nothing to take the address of. It lives until the end of the statement that created it, which is long enough to pass it to a function or to call a method on it. In the header of an `if`, `while`, `match` or `for` it [ends at another point](https://www.kairolang.org/docs/language/ownership/#temporaries).

These expressions are temporaries:

- a literal, an arithmetic or comparison result, and the result of a cast;
- a call that returns by value, and a brace initializer such as `P{x: 1}`;
- a field of a temporary (`make().x`): a part of a temporary is a temporary;
- `x?.m`, the null-safe access;
- an `if` expression, even when every arm is a place: the value is a copy of the arm;
- an element `s[i]` read from a string, a `char` decoded from its bytes: writing it is SC071E, and `&s[i]` is SC069E;
- an element read through an imported C++ `operator[]` that returns by value.

A temporary is read, copied, passed and moved freely. Because nothing else can see it, moving out of one needs no bookkeeping, and a move-only temporary is built in place where it is used.

```kairo
struct P { pub var x: i32 }

fn make() -> P { return P{x: 1} }
fn num() -> i32 { return 3 }

fn main() {
    var a = make().x       // read a field of a temporary
    var b = num() + 1      // read a temporary
    var p = make()         // the temporary becomes the value of p
}
```

Every write form is refused on a temporary. Each of these is a compile error:

```kairo
struct P { pub var x: i32 }

fn make() -> P { return P{x: 1} }
fn num() -> i32 { return 3 }
fn bump(@inout n: i32) { n += 1 }

fn main() {
    var o: P? = P{x: 1}
    num() = 5              // not assignable
    make().x = 4           // a field of a temporary is not assignable
    o?.x = 3               // x?.m is a temporary: not assignable
    var *p = &num()        // cannot take the address of a temporary
    bump(&num())           // cannot take the address of a temporary
}
```

A method can still be called on a temporary.

---

## Consumed value

A consumed value is what a place gives up when it is moved out of. The expression is still the name of the place, but at a transfer the compiler treats its value as taken: the receiver gets the value itself, with no copy, and the source place is moved-from afterwards.

A consumed value arises in two ways:

- A place whose type moves is passed to a by-value parameter, passed to a `@move` parameter, used to initialize a variable, assigned, or returned. The type decides this; there is no `move` keyword. `std::move(x)` asks for the same thing where the type would otherwise copy.
- An imported C++ function that returns `T&&` (Kairo spells it `ffi::mref<T>`) yields a consumed value.

To the receiver a consumed value behaves like a temporary: it has no address and is not assignable, and it binds to a parameter that takes ownership. The difference is on the source side. A temporary leaves nothing behind. A consumed value leaves its place moved-from.

```kairo
class File {
    pub var fd: i32
    pub fn File(self, fd: i32) { self.fd = fd }
    @move
    pub fn File(self, other: Self) { self.fd = other.fd; other.fd = -1 }
}

fn eat(@move f: File) {}

fn main() {
    var f = File(1)
    eat(f)                 // f is consumed here: f is now moved-from
    f = File(2)            // a whole new value makes the place live again
    var g = f              // consumed again: f is moved-from
}
```

```kairo
class File {
    pub var fd: i32
    pub fn File(self, fd: i32) { self.fd = fd }
    @move
    pub fn File(self, other: Self) { self.fd = other.fd; other.fd = -1 }
}

fn main() {
    var f = File(1)
    var g = f
    var h = f.fd           // compile error: 'f' is used after being moved
}
```

---

## What each category allows

| | Mutable place | Const place | Temporary | Consumed value |
|---|---|---|---|---|
| Read it | yes | yes | yes | yes |
| Assign to it | yes | no | no | no |
| Take its address with `&` | a `*T` | a `*const T` | no | no |
| Pass it as an `@inout` argument | yes | no | no | no |
| Pass it to a `const` parameter | borrowed | borrowed | borrowed until the end of the statement | borrowed until the end of the statement |
| Pass it to a by-value parameter or initialize a variable | copies, or moves a move-only value | copies; a type that cannot be copied is an error | moves, or is built in place | moves |
| Pass it to a `@move` parameter | moves; the place becomes moved-from | error | moves | moves |
| What the source holds afterwards | moved-from if it moved | unchanged | nothing | moved-from |

A "copies" cell is for a type that can be copied. A move-only type is moved from a place only when the place is a local, a by-value parameter, or a part of one; from a const place or through a pointer it is an error (SC182E, SC373E above).

---

## Categories in calls to C++

The same three categories decide which C++ overload an argument binds, so they matter at an interop boundary:

- `T&` binds a mutable place, and `const T&` binds anything.
- `T&&` binds a temporary or a consumed value. A move-only value passed there is consumed, with no `move` written, because its type decides.
- A forwarding reference `S&&`, where `S` is a parameter of the C++ function template, takes a place as `S = T&` and keeps it a place. A value of a type with no copy, passed to a forwarding reference whose result the callee returns, is borrowed and is a place there, so a template that wants only temporaries is not a candidate for it.

A call of an imported function that returns `T&` is a place, one that returns `T&&` is a consumed value, and one that returns `T` is a temporary. See [Reference returns from C++](https://www.kairolang.org/docs/language/functions-parameter-modes/#reference-returns-from-c).

---

## See also

- [Variables and Bindings](https://www.kairolang.org/docs/language/variables/)
- [Operators](https://www.kairolang.org/docs/language/operators/)
- [Ownership](https://www.kairolang.org/docs/language/ownership/)
- [Moves](https://www.kairolang.org/docs/language/moves/)
- [Function parameter modes](https://www.kairolang.org/docs/language/functions-parameter-modes/)
- [Pointers](https://www.kairolang.org/docs/language/pointers/)
- [Nullables](https://www.kairolang.org/docs/language/nullables/)
