
# Structures

Structs are plain data types, trivially copyable via `memcpy`. They exist for cases where you want a named bag of fields with aggregate initialization and no lifecycle management. A struct body may declare constructors and operator overloads; methods are added with [extends](https://www.kairolang.org/docs/language/extends/). If you need destructors, inheritance, or virtual dispatch, use a [class](https://www.kairolang.org/docs/language/classes/).

---

## Declaration

```kairo
struct Point {
    var x: f64
    var y: f64
}

var p = Point { x: 1.0, y: 2.0 }
p.x   // 1.0
```

The body contains field declarations (`var`, `const`, `eval`, `static`), nested type definitions, constructors and operator overloads. A named function in the body is an error (S048E): use [extends](https://www.kairolang.org/docs/language/extends/) to add methods.

---

## Aggregate Initialization

Structs are constructed with brace-delimited field assignment. All fields must be provided unless they have a default value at the declaration site. A field whose type has no default value (`bool`, an [enum with payloads](https://www.kairolang.org/docs/language/enums-adt/), a record without a default constructor, or an array of these) must have an initializer at its declaration; the struct is an error otherwise. A brace initializer may still replace that value:

```kairo
struct Color {
    var r: u8
    var g: u8
    var b: u8
    var a: u8 = 255
}

var red = Color { r: 255, g: 0, b: 0 }         // a defaults to 255
var blue = Color { r: 0, g: 0, b: 255, a: 128 } // explicit alpha
```

A field's default may read fields declared before it, and no others. Defaults run in declaration order, so a later field, or the field itself, is not built yet.

Field names are required in the initializer positional initialization is not supported. The order of fields in the initializer does not need to match the declaration order. Each field is named at most once: a second `a: ...` is an error. The fields run in the order written.

When a field whose type can be neither copied nor moved is written after a field declared ahead of it, the value is built in place, field by field: for a variable's initializer (array variables and C-style `for` variables included) and for a value only lent to a call (a `const` argument, a method's receiver, a record a field is read from). Temporaries the field values make live to the end of the declaration or statement. A global is built in place the same way a local is: its fields run in the order written. Anywhere else (a value returned, passed by value, stored in a nullable, or made in a range `for` header) write the fields in declaration order; the compiler reports SC001E. A `thread` global, an array global, a global with an attribute such as `@align`, and a record's `static` field still report SC001E.

A struct may declare constructors in its body. A struct that declares one is built through it, and a brace initializer for it is an error (SC088E):

```kairo
struct Celsius {
    var deg: f64
    fn Celsius(self, fahrenheit: f64) { self.deg = (fahrenheit - 32.0) * 5.0 / 9.0 }
}

var boiling = Celsius(212.0)   // boiling.deg is 100.0
```

To keep brace initialization and still offer construction logic, extend a factory function onto the struct:

```kairo
extend Color {
    static fn from_hex(hex: u32) -> Color {
        return Color {
            r: (hex >> 16 & 0xFF) as u8,
            g: (hex >> 8 & 0xFF) as u8,
            b: (hex & 0xFF) as u8,
        }
    }
}

var teal = Color::from_hex(0x008080)
```

---

## Visibility

All struct members default to `pub`. You can explicitly mark a member `priv` or `prot`, but the compiler emits a warning if you need access control on fields, a [class](https://www.kairolang.org/docs/language/classes/) is the better fit. Kairo enforces a `priv` field in its own checks, but a struct's fields stay public in its layout: a struct is a plain aggregate with the C layout, and a private field would change how C and MSVC pass it.

```kairo
struct Packet {
    var header: u32        // pub by default
    priv var checksum: u32 // legal but warned: consider using a class
}
```

Extended functions can be `pub`, `prot`, or `priv` without warning.

---

## Const and `mutable` Members

`const` members must be initialized at the declaration site or in the aggregate initializer. Unlike class `const` members, there is no constructor body to provide a one-shot assignment:

```kairo
struct Config {
    const VERSION: i32 = 1
    var name: string
}

var cfg = Config { name: "app" }
// cfg.VERSION = 2   // compile error: VERSION is const
```

`mutable` works the same as in classes the member can be modified even through a `const` reference:

```kairo
struct Metrics {
    var total: i32
    mutable var cache_hits: i32
}

fn report(const self: Metrics) {
    self.cache_hits += 1   // ok: mutable
    // self.total += 1     // compile error: total is not mutable, self is const
}
```

See [Classes](https://www.kairolang.org/docs/language/classes/#mutable-members) for the `mutable` rationale and usage guidance.

---

## Copy Semantics

Structs are always trivially copyable. Assignment and parameter passing use `memcpy`: there are no copy or move constructors, and `=` is not an overloadable operator on any type (SC055E):

```kairo
var a = Point { x: 1.0, y: 2.0 }
var b = a   // memcpy, a and b are independent copies
b.x = 9.0
a.x   // still 1.0
```

This is a hard guarantee. Extending a destructor (`fn op finally`), copy assignment (`fn op =`), or move assignment onto a struct is a compile error. If you need custom lifecycle management, use a [class](https://www.kairolang.org/docs/language/classes-lifecycle/#the-rule-of-three).

---

## Extends

A struct body holds fields, nested types, constructors and operator overloads. A named function in the body is an error (S048E, with a note to move it into an `extend` block or to declare a `class`), so behavior is added via `extend` blocks. An `extend` block can add methods, operators, and static functions:

```kairo
struct Vec2 {
    var x: f64
    var y: f64
}

extend Vec2 {
    fn length(const self) -> f64 {
        return std::sqrt(self.x * self.x + self.y * self.y)
    }

    fn op +(self, other: Vec2) -> Vec2 {
        return Vec2 { x: self.x + other.x, y: self.y + other.y }
    }

    fn op ==(const  self, other: Vec2) -> bool {
        return self.x == other.x && self.y == other.y
    }
}

var v = Vec2 { x: 3.0, y: 4.0 }
v.length()   // 5.0
```

### What extends can add

| Allowed | Not allowed |
|---|---|
| Methods | Constructors |
| Static functions | Destructors (`fn op finally`) |
| Arithmetic / comparison operators | Copy / move assignment (`fn op =`) |
| `fn op as` (type conversion) | |
| `fn op in` (iteration) | |

### Interface conformance

Structs implement interfaces through `extend ... impl`:

```kairo
interface Draw {
    fn draw(self) -> string
}

extend Vec2 impl Draw {
    fn draw(self) -> string {
        return f"({self.x}, {self.y})"
    }
}
```

The `extend` block and the struct definition must be in the same file the same restriction as Rust's `impl` blocks. See [Extends](https://www.kairolang.org/docs/language/extends/) for the full `extend` system and [Interfaces](https://www.kairolang.org/docs/language/interfaces/) for interface declarations.

---

## Generic Structs

[Type parameters](https://www.kairolang.org/docs/language/generics/) are declared in angle brackets before the struct name:

```kairo
struct <T> Pair {
    var first: T
    var second: T
}

var p = Pair<i32> { first: 10, second: 20 }
```

Generic extends must redeclare the type parameters:

```kairo
extend <T> Pair<T> {
    fn swap(self) -> Pair<T> {
        return Pair<T> { first: self.second, second: self.first }
    }
}
```

Constrain type parameters with `impl` or `derives` bounds:

```kairo
struct <T impl Ord> Range {
    var start: T
    var end: T
}
```

See [Requires Clauses](https://www.kairolang.org/docs/language/requires/) for the full constraint system.

---

## Nested Types

Structs can contain nested type definitions classes, enums, unions, other structs:

```kairo
struct Packet {
    var header: Header
    var payload: [byte]

    struct Header {
        var version: u8
        var length: u16
    }
}

var pkt = Packet {
    header: Packet::Header { version: 1, length: 64 },
    payload: [],
}
```

Nested types are accessed via `StructName::NestedType`. Interfaces cannot be nested they must be declared at the top level.

---

## No Inheritance

Structs do not support `derives`. If you need field inheritance, embed the struct:

```kairo
struct Base {
    var x: i32
}

struct Composed {
    var base: Base
    var y: i32
}

var c = Composed { base: Base { x: 10 }, y: 20 }
c.base.x   // 10
```

This keeps aggregate initialization unambiguous and avoids layout questions that inheritance introduces. If you need polymorphism or a type hierarchy, use [classes](https://www.kairolang.org/docs/language/classes-inheritance/#inheritance).

---

## Destructuring

Destructuring a struct by field name is not yet supported ([SC116E](https://www.kairolang.org/docs/language/diagnostics/#sc116e-a-feature-is-not-yet-supported)). Read the fields one at a time:

```kairo
struct Color {
    var r: u8
    var g: u8
    var b: u8
}

var color = Color { r: 255, g: 128, b: 0 }
var r = color.r
var g = color.g
var b = color.b
// r = 255, g = 128, b = 0
```

Tuples can be destructured; see [Variables](https://www.kairolang.org/docs/language/variables/#destructuring).

---

## Memory Layout

Struct layout follows the platform's C++ ABI padding and alignment rules. The compiler stores the fields in the order that leaves the least padding (by alignment, then size, widest first; fields that tie keep their declared order), so `sizeof`, `alignof` and field addresses report the stored layout, not the written one. Initializers, defaults, patterns and destruction keep declared order. A struct keeps its declared order when it is `ffi`, `@packed`, `@align`, holds a field with a constructor or a destructor, or is `@layout(declared)`. Control layout with [attributes](https://www.kairolang.org/docs/language/attributes-builtin/#layout):

```kairo
@packed
struct Tight {
    var a: u8    // offset 0
    var b: u32   // offset 1 (no padding)
}

@align(16)
struct Aligned {
    var data: [u8; 12]
}
```

Structs are always value types. A plain `var` declaration allocates on the stack. Heap allocation uses `@create T()`:

```kairo
var local = Point { x: 1.0, y: 2.0 }           // stack
var *heap = @create Point{ x: 1.0, y: 2.0 }    // heap
```

See [Pointers](https://www.kairolang.org/docs/language/pointers/) and [Tether](https://www.kairolang.org/docs/language/tether/) for allocation and pointer semantics.

---

## Forward Declarations

Structs can be forward-declared for use in [pointer types](https://www.kairolang.org/docs/language/pointers/) before the full definition is available:

```kairo
struct Node    // forward declaration

struct Tree {
    var root: unsafe *Node
}

struct Node {
    var value: i32
    var left: unsafe *Node
    var right: unsafe *Node
}
```

A forward declaration and its definition are one type, wherever each sits in the scope (the definition may even come first), and they must use the same keyword: `struct Node` followed by `class Node { ... }` is an error, with a fix-it to the definition's keyword. A type that is only forward-declared and never defined can be used through a pointer only: a field, base or variable holding it by value is an error, since its size is unknown.

A generic type may be declared without a body and given bodies only by partial specializations (`struct <T, V> F`, then `struct <T, V> F<*T, V> { ... }`). An instance a partial serves is complete. Every generic parameter of a partial specialization must appear in its pattern: `struct <P, U> Store<*P>` is an error (SC001E), because no use of `Store` can say what `U` is. A pattern may hold any type form, tuples and `[T]` included, at any depth. One no partial serves has no body and, like any forward-declared type, is usable through a pointer only.

Forward declarations also work inside a class body, with or without a trailing `;`:

```kairo
class Queue {
    struct Cell;
    var head: unsafe *Self::Cell
    struct Cell { var seq: u64 }
}
```

---

## Structs vs Classes

| | Struct | Class |
|---|---|---|
| Member default visibility | `pub` | `priv` for variables |
| Methods in body | No (use [extends](https://www.kairolang.org/docs/language/extends/)) | Yes |
| Constructors | No (aggregate init only) | Yes |
| Destructors | No | Yes |
| Copy semantics | `memcpy` (trivial) | Rule of Three |
| Inheritance | No | `derives` |
| Virtual dispatch | No | Yes |
| Aggregate initialization | Yes | No |

Use structs for plain data configuration records, protocol headers, math vectors, tuple-like types. Use classes when you need lifecycle control, inheritance, or encapsulation.

---

## Summary

```kairo
// Basic struct
struct Point {
    var x: f64
    var y: f64
}

var p = Point { x: 1.0, y: 2.0 }

// Generic struct
struct <T> Pair {
    var first: T
    var second: T
}

// Extend with methods and operators
extend Point {
    fn length(const self) -> f64 {
        return std::sqrt(self.x * self.x + self.y * self.y)
    }

    fn op +(self, other: Point) -> Point {
        return Point { x: self.x + other.x, y: self.y + other.y }
    }
}

// Extend with interface conformance
extend Point impl Draw {
    fn draw(self) -> string {
        return f"({self.x}, {self.y})"
    }
}

// Layout control
@packed
struct Header {
    var magic: u16
    var version: u8
    var flags: u8
}

// Composition over inheritance
struct Rect {
    var origin: Point
    var size: Point
}

var r = Rect {
    origin: Point { x: 0.0, y: 0.0 },
    size: Point { x: 100.0, y: 50.0 },
}
```

---

## See also

- [Classes](https://www.kairolang.org/docs/language/classes/)
- [Extends](https://www.kairolang.org/docs/language/extends/#structs)
- [Pattern Matching](https://www.kairolang.org/docs/language/pattern-matching/#struct-matching)
- [Class Lifecycle](https://www.kairolang.org/docs/language/classes-lifecycle/)
- [Variables](https://www.kairolang.org/docs/language/variables/#default-initialization)
- [Unions](https://www.kairolang.org/docs/language/unions/)
- [Enums](https://www.kairolang.org/docs/language/enums/)
- [Generics](https://www.kairolang.org/docs/language/generics/)
