
# Built-in Attributes

A built-in attribute is one the compiler handles itself, with no `macro @name` definition behind it. Each is written `@name` or `@name(args)` before the declaration, statement or expression it applies to, and an attribute that is not on this page is an error (see [Unknown and misplaced attributes](https://www.kairolang.org/docs/language/attributes/#unknown-and-misplaced-attributes)). For defining your own attributes, see [Attributes](https://www.kairolang.org/docs/language/attributes/).

## Summary

| Attribute | Applies to | Arguments | Effect |
|---|---|---|---|
| [`@packed`](#packed-and-align) | class, struct, union | none | Remove padding between members |
| [`@align(N)`](#packed-and-align) | class, struct, union, field, variable | `N`: a power of two | Raise the minimum alignment to `N` bytes |
| [`@pack(N)`](#packn) | class, struct, union | `N`: a power of two | Cap every member's alignment at `N` bytes |
| [`@fieldwidth(N)`](#fieldwidthn) | field of an integer, bool or plain enum type | `N`: 1 to the type's width in bits | Store the field in `N` bits |
| [`@overlap`](#overlap) | field | none | Mark a zero-sized field that shares storage with the next field |
| [`@layout(declared)`](#layoutdeclared) | class, struct, enum with payloads | `declared` | Keep the fields in declared order |
| [`@layout(c)`](#layoutc) | struct | `c` | Keep the fields in declared order; every field must be plain data |
| [`@relocatable`](#relocatable) | class, struct, union | none | Pass and return the record in registers where its layout allows |
| [`@likely`](#likely-unlikely-and-unpredictable) | `if`, or the `else` after a branch | none | The branch is expected to run |
| [`@unlikely`](#likely-unlikely-and-unpredictable) | `if`, or the `else` after a branch | none | The branch is expected not to run |
| [`@unpredictable`](#likely-unlikely-and-unpredictable) | `if` | none | The condition follows no learnable pattern |
| [`@unchecked`](#unchecked) | `eval if` | none | An import in an untaken branch is not resolved |
| [`@assume(cond)`](#assume) | a statement of its own | `cond`: a `bool` | The optimizer may take `cond` as true |
| [`@deprecated`](#deprecated) | any declaration | none, or one string | A warning at every use |
| [`@no_warn(CODE, ...)`](#no_warn) | any declaration | one or more warning codes | Drop those warnings inside the declaration |
| [`@unavailable`](#unavailable) | function, method, eval constant, enum variant, field | one string | Every use is an error |
| [`@must_use`](#must_use) | function, method | none | A warning at a call that drops the result |
| [`@unwind`](#unwind-and-no_unwind) | function, method | none | Let a C++ exception pass through |
| [`@no_unwind`](#unwind-and-no_unwind) | function, method | none | Keep the function non-unwinding, even under `-funwind` |
| [`@hot_path`](#hot_path-and-cold_path) | function, method | none | Optimize for speed |
| [`@cold_path`](#hot_path-and-cold_path) | function, method | none | Optimize for size, keep out of the way |
| [`@pure`](#pure) | function, method | none | The result depends only on inputs and readable memory |
| [`@no_inline`](#no_inline) | function, method | none | Never inline |
| [`@always_inline`](#always_inline) | function, method | none | Inline every call; a call that cannot be inlined is an error |
| [`@target("...")`](#target-and-set_file_target) | free function, method, static method with a body | one string of CPU feature names | Build the function with extra CPU features |
| [`@preserve_most`](#calling-conventions) | `priv` function, method | none | The callee saves nearly every general-purpose register |
| [`@preserve_all`](#calling-conventions) | `priv` function, method | none | As `@preserve_most`, plus most floating-point and vector registers |
| [`@preserve_none`](#calling-conventions) | `priv` function, method | none | The callee saves nothing |
| [`@open`](#open) | plain enum | none | The enum may hold any value of its underlying type |
| [`@implicit`](#implicit) | `fn op as` | none | The conversion applies without `as` |
| [`@copy`](#copy-and-move) | constructor | none | The copy constructor |
| [`@move`](#copy-and-move) | constructor, parameter | none | The move constructor; on a parameter, take the argument by move |
| [`@inout`](#inout) | parameter | none | The parameter is the caller's object, written back |
| [`@create`, `@try_create`](#the-allocation-attributes) | expression | `in: A` | Allocate and construct a `T` |
| [`@destroy`](#the-allocation-attributes) | expression | `in: A` | Destroy and free what a pointer points at |
| [`@alloc`, `@alloc_zeroed`](#the-allocation-attributes) | expression | `count:`, `size:`, `align:`, `in: A` | Allocate storage without constructing |
| [`@free`, `@resize`, `@resize_in_place`](#the-allocation-attributes) | expression | `size:`, `new_size:`, `align:`, `in: A` | Free or resize a block |
| [`@allocator(A)`](#allocator) | function, block, class, struct | `A`: an allocator type | Allocations in the body (or the object) come from `A` |
| [`@cxx::new`, `@cxx::delete`](#cxxnew-and-cxxdelete) | expression | none | C++'s own `new` and `delete` |
| [`@export("name")`](#export) | free function | one string: a C identifier | Also define the function as the C function `name`; on WebAssembly, export it under `name` |
| [`@strict`](#strict-and-relaxed) | any declaration | none | Rejected as an unknown attribute (SC145E) until Tether is implemented (0.5.0). Specified: Tether analyzes it in strict mode and borrow-checks the variable or type |
| [`@relaxed`](#strict-and-relaxed) | any declaration | none | Rejected as an unknown attribute (SC145E) until Tether is implemented (0.5.0). Specified: Tether analyzes it at the default level (all epoch checks, proven-safe mutable aliasing) |
| [`@global_allocator(A)`](#global_allocator) | a line of its own at file scope | `A`: an allocator type | The program's global allocator is `A` |
| [`@set_file_target("...")`](#target-and-set_file_target) | a line of its own, the first item of a file | one string of CPU feature names | Build every function of the file with extra CPU features |
| [`@init_priority(N)`](#init_priority) | variable at file or module scope | `N`: an integer literal, 401 to 65534 | Initializes the global ahead of those with a larger `N` or none |
| [`@link_section("name")`](#link_section) | free function with a body, variable at file or module scope | one string: a section name | Put the function or variable in that object-file section |
| [`@handler(oom)`](#program-handlers) | free function | none | Runs when an allocation gets no memory; `-> bool` asks for another try |
| [`@handler(crash)`](#program-handlers) | free function | none | Runs in place of the default when the program crashes |
| [`@handler(signal)`](#program-handlers) | free function | none | Runs in place of raising a signal the program raises itself, and for a fatal signal or CPU fault that the target delivers to the program |

An attribute written where it does not apply is an error that says where it does, with a fix-it that removes it. An attribute that takes no arguments rejects one (SC144E).

## Layout

### `@packed` and `@align`

| Attribute | Description | Applies to |
|---|---|---|
| `@packed` | Remove padding between members | Classes, structs, unions |
| `@align(N)` | Set minimum alignment to N bytes | Classes, structs, unions, fields, variables |

`@packed` lays the members out back to back at alignment 1, with no padding between them or at the end, as C's `__attribute__((packed))` does. `@align(N)` raises the alignment to N (it never lowers it below the natural alignment), and the size rounds up to a multiple of it. N is an integer literal, a power of two, at most 2^28; anything else is SC144E. On a field or a variable, `@align(N)` raises that member's or variable's alignment the same way. Together on one record, `@packed @align(N)` packs the members and aligns the whole to N, like `__attribute__((packed, aligned(N)))`.

```kairo
@packed struct P { var a: u8; var b: u32 }      // sizeof 5, alignof 1
@align(16) struct Q { var a: u8 }               // sizeof 16, alignof 16
@packed @align(4) struct PA { var a: u8; var b: u32 }   // sizeof 8, alignof 4
struct F { var a: u8; @align(8) var b: u8 }     // b at offset 8; sizeof 16
@align(32) var g: i32 = 1                       // a variable
```

A misplaced use is SC143E (`'@packed' applies only to a class, struct or union`; `'@align' applies only to a class, struct, union, field or variable`).

The layout the compiler computes for `sizeof` and `alignof` in a declaration-scope `eval if` is the same one the compiled code has, so a branch chosen on a record's size matches the size at run time. A heap allocation of an `@align(N)` type through `@create` is N-aligned: it asks the allocator for `alignof T`.

See [Classes](https://www.kairolang.org/docs/language/classes/#memory-layout-and-allocation) and [Structures](https://www.kairolang.org/docs/language/structures/#memory-layout) for layout details.

`@packed`, `@align`, `@pack(N)` and `@fieldwidth(N)` keep the declared field order.

### `@pack(N)`

`@pack(N)` caps every member's alignment at `N` bytes, as `#pragma pack(N)` does. `N` is a power-of-two literal up to 2<sup>28</sup>; any other argument is SC144E. `@pack(1)` is `@packed`, so `@pack(1) @align(N)` means the same as `@packed @align(N)`. A field's own `@align` raises its alignment above the cap. The cap applies to zero-sized fields too. `@packed` and `@pack(N)` on one record are SC476E, because they are two caps.

```kairo
@pack(2) struct P2 { var a: u8; var b: u32; var c: u8; var d: u64 }   // b at 2, d at 8; sizeof 16, alignof 2
@pack(4) struct P4 { var a: u8; var b: u64; var c: u16; var d: u32 }   // sizeof 20, alignof 4
@pack(2) @align(4) struct PA { var a: u8; var b: u32 }                  // sizeof 8, alignof 4
```

`@pack(N)` above 1 is SC477E when a base class is aligned above `N`, when the class has a virtual base, when a base's alignment is not known (a generic instance or an imported class), when a field's alignment is not known, and when the class's own vtable pointer is above `N` with two or more bases. A generic record and a derived class whose base fits the cap take `@pack(N)`. The record keeps its declared field order.

A field of a `@packed` or `@pack(N)` record is aligned to the cap (or its own `@align`). `&s.f`, `const &s.f` and passing it as an `@inout` argument are SC497E when the field's type needs more alignment than that; so is `&s.arr[0]` for a fixed array field `arr` of such a record. `unsafe &s.f` gives a raw pointer; reading and assigning a field need no reference.

### `@fieldwidth(N)`

`@fieldwidth(N)` stores a field in `N` bits. The field's type is an integer, `bool` or a plain enum (SC474E), and `N` runs from 1 to the type's width in bits, which is 1 for `bool` (SC144E). For a plain enum, N must hold every variant's value, plus a sign bit if the enum derives a signed type; otherwise it is SC144E. It applies only to a per-object field of a class, struct or union: not a `static`, `const` or `eval` field (SC143E), and not with `@align` (SC476E). A store keeps the low `N` bits of the value; reads and compound assignment (`s.f += 1`) work as on any field.

A bit-field has no address. `&s.f`, `const &s.f`, `unsafe &s.f`, `offsetof` of it, and passing it as an `@inout` argument are SC475E; copy the value into a local first.

The layout is the one that the target's C and C++ compilers give. On Linux, macOS, the BSDs, WebAssembly, and UEFI on riscv64 and loongarch64, a bit-field starts at the next free bit unless it would cross a storage unit of its type's alignment, and in a `@packed` record it never moves. On Windows (MinGW and MSVC), and on UEFI on x86_64, i686 and aarch64, a bit-field shares the open unit only when its type has the same size and there is room; otherwise it starts a new unit of its type's size, at the type's alignment. `sizeof`, `alignof` and `offsetof` report the target's layout:

```kairo
struct S { @fieldwidth(4) var a: u8; @fieldwidth(4) var b: u16; var c: u8 }   // sizeof 2 on Linux, 6 on Windows
```

A bit-field in a record that also holds a field that may be zero-sized, or in a `@pack(N)` record when its type is aligned above `N`, is SC477E. The record keeps its declared field order.

### `@overlap`

`@overlap` marks a zero-sized field that shares storage with the next field.

```kairo
struct Marker { }
struct Tagged { @overlap var m: Marker; var x: u8 }   // sizeof 1: 'm' takes no byte
struct Same { var m: Marker; var x: u8 }              // the same layout: every zero-sized field overlaps
```

A zero-sized field takes no byte whether or not it carries the attribute, so on such a field `@overlap` states what the layout does and changes nothing. It never moves a field that takes bytes: on a field with a size, or a field of a generic record that is zero-sized only in some instances, it is [SC443E](https://www.kairolang.org/docs/language/diagnostics/#sc443e-overlap-on-a-field-that-is-not-zero-sized). It applies to a field that each object stores, of a record that is not `ffi`; on a static field, a field of an `ffi` record or anything that is not a field it is SC143E. It takes no arguments (SC144E).

### `@layout(declared)`

The compiler stores the fields of a struct, a class and an enum variant's payload in the order that leaves the least padding. `@layout(declared)` keeps one record in the order written, without the `ffi` linkage that also pins it:

```kairo
@layout(declared) struct Wire { var kind: u8; var len: u64; var crc: u8 }   // stored kind, len, crc
```

It applies to a class, a struct and an enum with payloads (it keeps every variant's payload in declared order). On a union, a plain enum or anything that is no record it is SC143E; any argument but the word `declared` or `c` is SC144E. On a record with `ffi` linkage, which keeps declared order already, it changes nothing and is warned (SC495W). OPT003W still reports such a record when its declared order wastes padding.

### `@layout(c)`

`@layout(c)` marks a struct as plain data laid out the way a C header declares it. The fields stay in the order written, as with `@layout(declared)`, and every field must be trivial: copied and destroyed as its bytes, with no code run.

```kairo
@layout(c) struct Timespec { var sec: i64; var nsec: i64 }   // ok
@layout(c) struct Named { var id: u32; var name: string }    // SC397E: 'name' is not trivial
```

A field of a `string`, a `[T]`, a map, a class with `op finally`, or a struct, enum, array or nullable holding one of these is SC397E. So is a field that holds by value a struct or class the compiler stores in another order than declared (put `@layout(declared)` or `@layout(c)` on it; the fix-it does), and a field whose type is a generic parameter, since the attribute asserts plain data where it is written, before any instance is known. A pointer field is plain data. A `@layout(c)` struct may be passed to an `ffi "c"` function by value or through a pointer. On a class, an enum or a union it is SC143E.

### `@layout` and `ffi`

`@layout` and `ffi` are different things, and a record can have either, both or neither. `@layout` states how the fields of a record are stored, and the compiler checks it where the record is written. `ffi "c"` and `ffi "c++"` state which language's linkage a declaration has. On a type that Kairo defines, `ffi` also keeps the fields in declared order, and it checks nothing about what the fields are.

| | `@layout(declared)` | `@layout(c)` | `ffi "c"`, `ffi "c++"` |
|---|---|---|---|
| States | the order written is the order stored | plain data in the order a C header declares it | the language of the record's linkage |
| Field order | declared | declared | declared |
| A field may be | any type | plain data only (SC397E) | any type, `string`, generic and class fields included |
| Written on | a class, a struct, an enum with payloads | a struct | a struct, a class, a union |
| Padding lint (OPT003W) | reported | reported | not reported |
| In an f-string | `Dl { a: 1, b: 2 }` | `Cl { a: 1, b: 2 }` | `Fc @ 0x7ffd...`, the record's address |

All three satisfy [SC394E](https://www.kairolang.org/docs/language/diagnostics/#sc394e-a-reordered-struct-at-an-ffi-c-signature): a struct stored in another order cannot appear in an `ffi "c"` signature, by value or through a pointer, and any of the three keeps the order C expects. A record with `ffi` linkage already keeps declared order, so `@layout(declared)` on it changes nothing and is SC495W; `@layout(c)` on it is accepted and adds the plain-data check (SC397E).

`@layout(c)` is the one to write when C reads the struct, because the compiler then refuses a field that C cannot hold as bytes:

```kairo
@layout(c) struct Header { var tag: u8; var len: u64; var crc: u8 }   // stored tag, len, crc; sizeof 24
ffi "c" fn send(h: *Header) -> i32                                    // ok: Header keeps its declared order

struct Loose { var tag: u8; var len: u64; var crc: u8 }                // stored len, tag, crc; sizeof 16
ffi "c" fn bad(h: *Loose) -> i32                                      // error SC394E
```

`@layout(declared)` is the one to write for a Kairo record that needs a fixed order and owns data, such as a record that is serialized field by field:

```kairo
@layout(declared) struct Entry { var kind: u8; var name: string; var size: u64 }   // ok
@layout(c) struct Raw { var kind: u8; var name: string }                           // error SC397E
```

`ffi` on a record Kairo defines declares the record's linkage; it does not say what the fields may be, so a `string` field is accepted there and `@layout(c)` refuses it.

A header's own type, imported with `ffi "c"` or `ffi "c++"`, is defined by the C or C++ compiler, and Kairo adopts its layout. A type you write in Kairo is a new definition even inside an `ffi` block, and it must match the C side by hand. The header that Kairo generates for a module is the same whichever of the four forms a record uses. See [The `ffi` keyword](https://www.kairolang.org/docs/language/c-cpp-calling/#the-ffi-keyword).

### `@relocatable`

`@relocatable` says the record may be moved by copying its bytes, so a record with a destructor or a `@move` / `@copy` constructor is passed and returned the way a plain struct of the same layout is: in registers when it is small enough, where it would otherwise go through memory. A by-value parameter of such a type is destroyed by the function that receives it, not by the caller. In LLVM IR a small such record is passed as an integer register value, not through a pointer.

```kairo
@relocatable
class Handle {
    pub var fd: i32
    pub fn Handle(self, fd: i32) { self.fd = fd }
    @move pub fn Handle(self, other: Self) { self.fd = other.fd; other.fd = -1 }
    pub fn op finally(self) { }
}

fn take(h: Handle) -> i32 { return h.fd }   // h arrives in a register

fn main() -> i32 { return take(Handle(7)) }
```

Use it only on a type that holds no pointer into itself. The attribute takes no arguments, and it applies only to a class, struct or union (SC143E). It is an error (SC356E) on a record that is polymorphic, whose transfer constructors are deleted, or that holds a base or field that is not relocatable. A type is relocatable when it is one of these:

- a number, `bool`, `char`, any pointer, a plain enum, an `unsafe fn` pointer, or a slice;
- a record marked `@relocatable`;
- a record with no destructor and no `@copy` or `@move` constructor of its own, no virtual function, and only relocatable bases and fields;
- a fixed array or a tuple of relocatable types;
- an enum with payloads, or a `T?` that is not a pointer, only when every payload is trivially copyable and trivially destroyed;
- a C++ type whose copy and move constructors and destructor are trivial for calls, or one marked `[[clang::trivial_abi]]`.

A by-value `@relocatable` parameter is destroyed by the function that receives it, so such a function is never inferred `const` or `@pure`, and a hand-written `const fn` or `@pure` function that takes one is SC200E. The attribute changes the calling convention on the Itanium ABI targets (Linux, macOS, the BSDs). On the `windows-msvc` targets the calling convention is unchanged; the record is still relocatable to `__builtin_is_trivially_relocatable`. A record's layout and size are the same with and without it.

## Branch hints

### `@likely`, `@unlikely` and `@unpredictable`

| Attribute | Description | Applies to |
|---|---|---|
| `@likely` | Condition is expected to be true | `if` statements |
| `@unlikely` | Condition is expected to be false | `if` statements |
| `@likely` / `@unlikely` before `else` | Hint for the `else` or `else if` branch that follows | `else`, `else if` |
| `@unpredictable` | Condition follows no pattern a branch predictor can learn: the optimizer may compute both sides and select, with no jump | `if` statements |

`@likely` and `@unlikely` also go between a branch's closing `}` and the `else` after it; each hint is for the branch it precedes.

```kairo
fn pick(a: bool, b: bool) -> i32 {
    @likely if a {
        return 1
    } @unlikely else if b {
        return 2
    } @unlikely else {
        return 3
    }
}
```

`@unpredictable if c { ... }` is the attribute form of the intrinsic [`__builtin_unpredictable(c)`](https://www.kairolang.org/docs/library/core/intrinsics/), which returns its `bool` argument. The intrinsic carries the hint only when its call is an `if`'s whole condition; written anywhere else (negated, inside `&&`, stored in a variable), the hint is lost. A const or `@pure` function may call it.

```kairo
fn pick(c: bool) -> i32 {
    @unpredictable if c { return 10 }
    return 20
}
```

On any other statement (`@likely while false { }`) or on a declaration, the error is SC143E: `'@likely' applies only to an 'if' statement`.

See [Control Flow](https://www.kairolang.org/docs/language/control-flow/#branch-hints) for branch prediction hints.

### `@unchecked`

```kairo
@unchecked eval if defined!(__kernel_build__) {
    import kernel::console          // no error on a target that has no such module
}
```

`@unchecked` before an [`eval if`](https://www.kairolang.org/docs/language/eval/#eval-if) skips one check: in a branch the target does not take, an `import` is not resolved and its module is not loaded, so a module or a name that exists only on another target is no error there. Without it, that `import` must resolve on every target (R011E, R015E). A taken branch is checked as usual. The attribute covers every arm of the `else if` chain and any `eval if` nested in a skipped arm; an `eval if` nested in the taken arm needs its own.

It works when the condition can be decided before imports are resolved: a literal, or [`defined!`](https://www.kairolang.org/docs/language/macros-builtin/#conditional) of a Kairo macro, a `-D` name or a target macro. With a condition that reads an `eval` constant it has no effect. On anything else than an `eval if` the attribute is SC143E.

### `@assume`

`@assume(cond)` tells the optimizer to take `cond` as true from here on; it is undefined behaviour if `cond` is false. It is not an attribute on anything: it is a statement on its own line.

```kairo
fn half(n: i32) -> i32 {
    @assume(n > 0)
    return n / 2
}
```

Outside an [`unsafe`](https://www.kairolang.org/docs/language/unsafe/) block, `@assume` and `__builtin_unreachable()` are a warning ([SC362W](https://www.kairolang.org/docs/language/diagnostics/#sc362w-an-unchecked-assumption-outside-unsafe)) from `-O1` up, where the assert is stripped and a false condition is undefined behavior. At `-O0` the condition is asserted and there is no warning. Wrapping the statement in `unsafe` acknowledges the risk:

```kairo
fn f(n: i32) -> i32 {
    @assume(n > 0)             // warning at -O1 and above
    unsafe { @assume(n > 1) }  // acknowledged: no warning
    return n
}
```

## Diagnostics

### `@deprecated`

`@deprecated` (with no argument) or `@deprecated("message")` makes every use of the declaration a warning (SC146W) that names it and the message, with a note at the attribute. It applies to any declaration: a function, a type, a variable, a field. The declaration itself is not reported, and neither is a use inside it. Any argument other than one string literal is SC144E.

```kairo
@deprecated("use read_all instead")
fn read() -> i32 { return 0 }

fn main() -> i32 { return read() }   // warning: 'read' is deprecated: use read_all instead
```

On a `@copy` constructor, `@deprecated` also reports every implicit copy (SC354W): a variable initialized from another, a by-value argument, a field initializer, an assignment, a returned field, a tuple or container literal, a loop binder, a closure capture. A copy of a struct, tuple, nullable or container that holds such a value is reported too, and the warning names the part. When the type has a `copy()` method, the warning carries a fix-it that appends `.copy()`.

```kairo
class Text {
    pub var n: i32
    pub fn Text(self, n: i32) { self.n = n }
    @deprecated("copy with .copy()")
    @copy pub fn Text(self, const other: Self) { self.n = other.n }
    pub fn copy(const self) -> Text { return Text(self.n) }
}

fn take(t: Text) -> i32 { return t.n }

fn main() -> i32 {
    var a = Text(1)
    var b = a            // warning: implicit copy of a 'Text'
    var c = a.copy()     // no warning
    return take(a) + b.n + c.n   // warning: take() takes its Text by value
}
```

Not reported: a returned local or by-value parameter (it is moved), a `const` parameter (nothing is copied), a copy inside a generic function's body, and a copy made inside C++ code the value is passed to by reference (`cxx::std::vector<Text>::push_back(a)`).

### `@no_warn`

`@no_warn(CODE, ...)` drops those warnings wherever they are reported inside the declaration, by any stage of the compiler. Each code must be a warning code (`SC031W`): an unknown code is an error, and so is an error code, since an error cannot be suppressed. With no code the attribute is an error too (SC144E).

```kairo
@no_warn(SC031W)
fn f() -> i32 { var y: i32 = 1 as i32; return y }   // no redundant-cast warning

fn g() -> i32 { var y: i32 = 1 as i32; return y }   // warning: redundant cast
```

`@no_warn` also covers warnings the parser reports inside the declaration, such as S055W. Lexer and preprocessor warnings, such as S025W, are not covered.

### `@unavailable`

`@unavailable("reason")` makes every use of a function, a method, an `eval` constant, an enum variant or a field a compile error (SC396E) that names the declaration and the reason, with a note at the attribute. A use is a call, a function value of it, a reference to the constant, a variant named in an expression or a `match` pattern, or a read or write of the field. A function may be a signature with no body, and it is never compiled. A marked variant or field stays in its type's layout. A use inside another `@unavailable` declaration is not reported, so declarations that depend on each other can be marked together. The argument is exactly one string literal (SC144E otherwise). On anything else, and on a virtual method or an override, the attribute is SC143E. An `@unavailable` member does not meet an interface requirement.

```kairo
eval if defined!(HAS_DUP) {
    fn dup(fd: i32) -> i32 { return fd + 1 }
} else {
    @unavailable("this target has no dup")
    fn dup(fd: i32) -> i32
}

fn main() -> i32 { return dup(1) }   // error without HAS_DUP: 'dup' is unavailable: this target has no dup
```

### `@must_use`

`@must_use` marks a function or method whose result must not be ignored. A call written as a statement, which drops the result, warns (SC268W).

```kairo
@must_use
fn save(const path: string) -> bool { return path.size() > 0 }

fn main() {
    save("a.txt")               // warning SC268W: the result of 'save' is dropped
    var _ = save("b.txt")       // dropped on purpose
    if save("c.txt") { }        // used
}
```

The attribute takes no arguments (SC144E) and applies only to a function or a method (SC143E on a type).

## Unwinding

### `@unwind` and `@no_unwind`

| Attribute | Description | Applies to |
|---|---|---|
| `@unwind` | Let a C++ exception pass through this function | Functions, methods |
| `@no_unwind` | Keep the function non-unwinding, even under `-funwind` | Functions, methods |

Every Kairo function is `nounwind` in LLVM IR: a C++ exception that reaches a Kairo frame terminates the program (`std::terminate`). `@unwind` removes `nounwind` from one function, so a C++ exception thrown by a C++ callee unwinds through it to the next frame up. The `-funwind` flag removes it from every function in your own files, closures included; `@no_unwind` keeps it on one function even then. Marking one function both is an error (SC267E), and `@no_unwind` wins.

```kairo
fn add(a: i32, b: i32) -> i32 { return a + b }
@unwind fn relay(x: i32) -> i32 { return x }
@no_unwind fn keep(x: i32) -> i32 { return x }
```

Writing `@unwind` or `@no_unwind` on any one declaration of a function covers all of them: a [forward declaration](https://www.kairolang.org/docs/language/functions-declarations/#forward-declarations), the declaration inside a class, or the [out-of-line definition](https://www.kairolang.org/docs/language/classes-out-of-line/).

```kairo
class Counter {
    var n: i32
    @unwind fn get(const self) -> i32     // declared here...
}

fn Counter::get(const self) -> i32 { return self.n }   // ...so this definition is not noexcept either
```

A closure cannot carry `@unwind` yet: written before a closure, it is an expression attribute, which is not supported. A closure follows `-funwind`. On anything but a function the error is SC143E.

See [Exceptions](https://www.kairolang.org/docs/language/c-cpp-exceptions/#exceptions) for how C++ exceptions move through Kairo code.

## Function hints

### `@hot_path` and `@cold_path`

| Attribute | Description | LLVM IR | Applies to |
|---|---|---|---|
| `@hot_path` | The function runs often: optimize it for speed and keep it close to other hot code | `hot` | Functions, methods |
| `@cold_path` | The function runs rarely (error handling, setup): optimize it for size and keep it out of the way | `cold` | Functions, methods |

```kairo
@hot_path fn next(state: *u64) -> u64 { *state = *state * 6364136223846793005 + 1; return *state }
@cold_path fn report_failure(code: i32) { }
```

`@hot_path` together with `@cold_path` on one function is an error (SC147E), and either on something that is not a function (`'@hot_path' applies only to a function`) is SC143E with a fix-it that removes it.

### `@pure`

| Attribute | Description | LLVM IR | Applies to |
|---|---|---|---|
| `@pure` | The function's result depends only on its inputs and memory it can read, and it writes nothing else | `memory(read)` | Functions, methods |

```kairo
struct Vec3 { var x: f64; var y: f64; var z: f64 }
@pure fn length_sq(v: *Vec3) -> f64 { return v->x * v->x + v->y * v->y + v->z * v->z }
```

Each hint on this page is a promise to the optimizer, written on the function and checked where the compiler can. `@pure` is checked. The function must return a value, must not be `-> !`, `@unwind`, `virtual` or an interface requirement (an override would not be held to the promise), and its result type must not own memory. In its body the compiler reports (SC200E):

- a write to a global or `static` variable, or to a record's `static` field;
- an assignment through a pointer (`*p = x`, `p->field = x`, `p[i] = x`), through a field that is a C++ reference, to a field of `self`, or to an `@inout` parameter;
- a call to anything that is not a const function, another `@pure` function, an `eval fn` or a side-effect-free compiler intrinsic; a user operator is a call too, and a call through a function value or an interface requirement is always an error. The bit intrinsics (`__builtin_ctz`, `__builtin_clz`, `__builtin_popcount`, `__builtin_bswap`, `__builtin_rotl`, `__builtin_rotr`) are side-effect free. `__builtin_copy` is allowed when its destination is the function's own local: its address, an element of a local array, or a field of a local reached by `.`; a field that is a C++ reference names the object it refers to, so its address is not the local's storage; any other destination is an error;
- making a value that owns memory (a `string`, an f-string, a vector, a local of such a type, a by-value copy of one);
- `assert`, `unwrap!`, an asserting downcast, `delete`, inline C++, `spawn`, `thread` and `await`;
- a `for ... in` loop over anything but a range (`0..n`) or a fixed-size array.

```kairo
static counter: i32 = 0
@pure fn bump() -> i32 { counter += 1; return counter }   // error: 'bump' is @pure, so it cannot write the global 'counter'
@pure fn nothing() { }                                    // error: 'nothing' is @pure but returns no value
```

Reading globals and reading through pointers is allowed; that is the difference between `@pure` and a [const function](https://www.kairolang.org/docs/language/functions-declarations/#const-functions), which may read only its own inputs. A `@pure` function whose result changes between calls with the same arguments because something else wrote the memory it reads is fine: the optimizer only merges calls when no write could have happened in between.

A call that can crash, by an integer division by zero or an index out of bounds for example, is not dropped, merged or moved, even when the function is `@pure`.

By default the compiler also finds the functions that keep the const or `@pure` promise without saying so, by the same rules, and gives them the same attribute, on their declaration in every file that imports them. `-fno-infer-purity` turns this off.

A named predicate the compiler proves has no effect, cannot stop the program, has no loop and reads through no pointer but its arguments may also be run by `std::iter` on elements past the one that ends a scan. `find`, `position`, `any`, `all`, `skip_while` and `take_while(p).count()` over a slice of numbers (or its `rev()`) test 32 elements at a time with such a predicate. The answer is the same as a loop over the items gives. Two things differ: a thread that writes those later elements during the scan races with it, and the predicate runs up to 32 times more often. A predicate that must see only the elements up to the deciding one should be a closure, or contain a loop or an effect.

### `@no_inline`

| Attribute | Description | LLVM IR | Applies to |
|---|---|---|---|
| `@no_inline` | Never inline the function: it keeps its own symbol and its own code, as for a benchmark kernel or a rarely taken path kept out of its caller | `noinline` | Functions, methods |

```kairo
@no_inline fn k(a: i32, b: i32) -> i32 { return a + b }
```

### `@always_inline`

| Attribute | Description | LLVM IR | Applies to |
|---|---|---|---|
| `@always_inline` | Inline every call of the function, whatever the optimizer's cost model says, at every optimization level | `alwaysinline` | Functions, methods |

```kairo
@always_inline
pub inline fn mix(h: u64, x: u64) -> u64 { return (h ^ x) * 0x100000001b3 }
```

A call that cannot be inlined is a compile error naming the reason (SC401E), never a call left out of line:

- the function has no body: an `ffi` declaration, a declaration with no definition, an interface requirement;
- it is `virtual` or an `override`: a call through the base runs whichever override the object has;
- it is a generator or an `async` function: a call makes its frame, and the body runs when the frame is resumed, not in the caller;
- another file can call it and it is not `inline`: that file sees only the declaration. A `priv` function needs no `inline`, since every caller is in its file, and a generic function's body reaches its callers already. `@always_inline` does not make a function `inline`; the fix-it writes the word;
- it calls itself, directly or through other functions;
- it is used as a value: passed as an argument, stored, or its address taken. A call through the value is an indirect call. Wrap it in a closure that calls it if a value is needed.

Every declaration of the function carries `@always_inline` or none does, as with `inline` (R039E). `@always_inline` and `@no_inline` on one function, on one declaration or on two, is SC400E. An attribute that applies only to a function, written before an expression other than a closure (`var y = @always_inline f(1)`), is SC143E; the fix-it removes it.

## Target features

### `@target` and `@set_file_target`

`@target("avx2,fma")` builds one function with CPU features the build's level does not have. The string is a comma-separated list of the target architecture's CPU feature names, with no spaces and no `+`. Inside the function the [lane vector](https://www.kairolang.org/docs/language/lane-vectors/) operators and `__builtin_simd_` forms use the instructions of those features, and the imported intrinsics that need them can be called. Every width of lane vector still compiles in every function; the attribute only changes which instructions the function gets.

```kairo
import std::io

type f32x8 = __builtin_f32x8

@target("avx2,fma")
fn axpy8(a: *f32x8, x: *f32x8, y: *f32x8) {
    unsafe { *y = *a * *x + *y }
}

fn main() -> i32 {
    var a = __builtin_simd_splat<f32x8>(2.0)
    var x = __builtin_simd_splat<f32x8>(3.0)
    var y = __builtin_simd_splat<f32x8>(1.0)
    unsafe { axpy8(&a, &x, &y) }              // the caller is not built with avx2 or fma
    io::println(f"{y}")                       // [7, 7, 7, 7, 7, 7, 7, 7]
    return 0
}
```

A feature the target architecture does not have is an error (SC144E): guard the function with `eval if defined!(__x86_64__)`. `@target` only adds features. A name with a `no-` prefix, `cpu=`, `tune=`, an empty string or element, a name given twice, and a second `arch=` are errors.

One element may be `arch=<level>`, which stands for the features of a named level of the architecture and what they imply: `x86-64`, `x86-64-v2`, `x86-64-v3` and `x86-64-v4` on x86; `armv8-a` to `armv9.7-a` on AArch64; the RISC-V profiles such as `rva22u64`; `mvp` and `lime1` on WebAssembly; `la64v1.0` and `la64v1.1` on LoongArch; `arch8` to `arch15` on s390x. A level at or below the build's own adds nothing. A CPU name (`arch=haswell`) is not a level, and 32-bit ARM, PowerPC and MIPS have no levels: name the features. An unknown level is SC144E, and the note lists the ones that exist.

```text
error [SC144E]: unknown arch level 'x86-64-v5' for x86-64
  note: the levels are x86-64, x86-64-v2, x86-64-v3 and x86-64-v4
```

**Where it goes.** A free function, a method or static method with a body, an `inline` function, a generic function (every instance carries it), and the bodiless prototype of an imported function (it states how that function was built). It is an error (SC143E) on `main`, an `eval fn`, an `async` function or a generator, a virtual method or override, a method that implements an interface requirement, a `@handler(crash)`, `@handler(oom)` or `@handler(signal)` function, and anything that is not a function: each of those is entered with no call that could check the CPU. Every declaration of a function states the same `@target` (SC462E otherwise), and two functions that differ only in `@target` are a redefinition. There is no automatic choice between versions: a program picks one by its own check.

**Calling it.** A call from a function without all of the callee's features is allowed only in an `unsafe` context: the programmer states that the CPU was checked, and running it on a CPU without them is an illegal instruction. Outside one it is an error with an `unsafe` fix-it. An imported function that is always inlined (the vendor intrinsics) needs its features in the caller and cannot be called without them even in `unsafe`. Operator syntax, constructors, destructors, copies and moves are calls with no place to write `unsafe`, so reaching one that needs features the caller lacks is an error. Taking a `@target` function as a value (a function pointer or closure) drops its features and needs `unsafe`. A closure inside a `@target` function does not carry the attribute.

Detecting the CPU is the program's job: `std::sys::cpu` reports only the features the operating system or the start code enabled. On WebAssembly there is no run-time detection and a module that holds an instruction the engine lacks does not load at all, so every feature a `@target` names there must already be in the build's level (`--mcpu`); the attribute then states what the build has.

`defined!(__AVX2__)` inside a `@target("avx2")` function is decided by the file's level, not the function's: code that uses the features does not test for them.

A 256-bit or 512-bit lane vector passed by value between two functions with different features is an error; pass a pointer, or give both the same `@target`. See [Passing a vector by value](https://www.kairolang.org/docs/language/lane-vectors/#passing-a-vector-by-value).

`@set_file_target("avx2,fma")` does the same for a whole file. It is not an attribute of the declaration after it: it stands on a line of its own and is the first item of the file, with only comments and blank lines before it, as `@global_allocator` stands at file scope. The string has the grammar of `@target`, `arch=` included. One per file; inside a `module` block or a function, or after another item, is S116E, and a second time is S115E.

```kairo
@set_file_target("avx2,fma")

type f32x8 = __builtin_f32x8

pub fn scale(p: *f32x8, k: f32) {
    unsafe { *p = *p * __builtin_simd_splat<f32x8>(k) }
}

pub fn level() -> i32 {
    eval if defined!(__AVX2__) {
        return 2
    } else {
        return 1
    }
}
```

Every function the file declares is built with the features, and `defined!` in the file follows the line: `defined!(__AVX2__)` is true above. A file that imports it sees the line as part of its interface, so a call into it from a file built without the features needs `unsafe`, as for a `@target` function. Build every file of a program with one `--mcpu`; the per-level differences are in the source. The file cannot declare `main`, a virtual method or override, a method that implements an interface requirement, an `async` function or generator, a handler, or a global or static whose initializer runs code; each is SC431E with a note at the line. A function in the file may add its own `@target`.

An `inline` function of the file whose body names a header function or variable that only the file's level declares (one behind `#ifdef __AVX2__`) is built once, in the file's own object, and other files call that copy. A generic function that names one, or an `inline` one that takes or returns a lane vector by value in a form the build's level passes differently, is an error (SC473E). Taking the address of such a header function is SC471E, and importing a header that runs code when the program loads is SC472E.

The multiply-and-add fusion of lane and scalar code is decided per function by the function's features: under the default `--fp-contract`, a function with `fma` fuses `a * b + c` even in a build whose level has none. See [Compliance](https://www.kairolang.org/docs/compilence/#floating-point-ieee-754-2019).

## Calling conventions

| Attribute | Description | LLVM IR | Applies to |
|---|---|---|---|
| `@preserve_most` | The callee saves nearly every general-purpose register: for a rarely taken slow path called from hot integer code | `preserve_mostcc` | `priv` functions and methods |
| `@preserve_all` | As `@preserve_most`, and the callee also saves most floating-point and vector registers | `preserve_allcc` | `priv` functions and methods |
| `@preserve_none` | The callee saves nothing: for tail-call-heavy dispatch, such as an interpreter's opcode handlers | `preserve_nonecc` | `priv` functions and methods |

```kairo
@preserve_most
priv fn slow(n: usize) -> usize { return n + 1 }

@preserve_all
priv fn slow_fp(x: f64) -> f64 { return x + 1.0 }

@preserve_none
priv fn dispatch(n: usize) -> usize { return n + 2 }
```

At most one per function (two are SC133E), never on a function C or C++ can see, and only on x86-64 and AArch64 (SC137E elsewhere). On anything but a function the error is SC143E. See [Calling conventions](https://www.kairolang.org/docs/language/functions-declarations/#calling-conventions) for the rules and the register table.

## Enums

### `@open`

| Attribute | Description | Applies to |
|---|---|---|
| `@open` | The enum may hold any value of its underlying type: no checked `as`, no niche | Plain enums |

A plain enum is closed by default; see [Closed and open enums](https://www.kairolang.org/docs/language/enums-plain/#closed-and-open-enums).

```kairo
@open enum Signal derives u8 {
    Hup = 1,
    Int = 2,
    Kill = 9,
}

fn main() -> i32 {
    var s = 15 as Signal    // fine: Signal is open, 15 is a value it may hold
    return (s as u8) as i32
}
```

Without `@open`, `15 as Signal` is SC252E, with a fix-it that adds `@open`. `@open` on anything but a plain enum is SC143E (`only a plain enum can be open`).

## Conversions

### `@implicit`

| Attribute | Description | Applies to |
|---|---|---|
| `@implicit` | Lets a conversion operator apply without `as` | `fn op as` in a type's body or an extension |

```kairo
struct Name {
    var first: string
    var last: string
    @implicit fn op as (const self) -> string {
        return f"{self.first} {self.last}"
    }
}

fn greet(who: string) -> usize { return who.size() }

fn main() -> i32 {
    var n = Name { first: "Ada", last: "Lovelace" }
    return greet(n) as i32   // n as string, applied implicitly
}
```

On any other function the error is SC115E: `'@implicit' applies only to a conversion operator`. See [Implicit `op as`](https://www.kairolang.org/docs/language/operator-overloading/#implicit-op-as) for the rules.

## Ownership and lifecycle

### `@copy` and `@move`

| Attribute | Description | Applies to |
|---|---|---|
| `@copy` | The constructor that copies: `@copy fn T(self, const other: Self)` | Constructors |
| `@move` | The constructor that moves: `@move fn T(self, other: Self)` | Constructors |
| `@move x: T` | On a parameter: the argument is taken by move | Parameters |

`@copy` or `@move` on a function that is not a constructor (no `self`, or a free function) is an error (SC143E). A `@move` constructor of a class with a destructor must leave its source empty; one that only reads `other` warns (SC377W), since C++ containers destroy the moved-from source.

```kairo
class Buffer {
    pub var n: i32
    pub fn Buffer(self, n: i32) { self.n = n }
    @copy
    pub fn Buffer(self, const other: Self) { self.n = other.n }
}

class UniqueFile {
    pub var fd: i32
    pub fn UniqueFile(self, fd: i32) { self.fd = fd }
    @move
    pub fn UniqueFile(self, other: Self) { self.fd = other.fd; other.fd = -1 }
}

fn main() -> i32 {
    var a = Buffer(3)
    var b = a              // copies
    var f = UniqueFile(4)
    var g = f              // moves
    return a.n + b.n + g.fd
}
```

On a type the error is SC143E (`'@copy' applies only to a copy or move constructor`). The transfer constructor's rules, and the parameter form of `@move`, are in [Classes: lifecycle](https://www.kairolang.org/docs/language/classes-lifecycle/#attribute-syntax) and [Parameter modes](https://www.kairolang.org/docs/language/functions-parameter-modes/).

### `@inout`

| Attribute | Description | Applies to |
|---|---|---|
| `@inout x: T` | The parameter is the caller's object, written back | Parameters |

`@inout` and `@move` on a parameter are passing modes, not attributes of the declaration: they are written before the parameter name and are allowed only on the parameter of a function or closure.

```kairo
class Buffer {
    pub var n: i32
    pub fn Buffer(self, n: i32) { self.n = n }
    @move pub fn Buffer(self, other: Self) { self.n = other.n }
}

fn bump(@inout x: i32) { x += 1 }
fn consume(@move b: Buffer) -> i32 { return b.n }

fn main() -> i32 {
    var n: i32 = 5
    bump(&n)               // an @inout argument is written &n
    var b = Buffer(10)
    return n + consume(b)  // a @move argument is written bare
}
```

Anywhere else (`var y: @inout i32`, `var @inout z: i32`) is S069E; before a function it is SC143E (`'@inout' is a parameter passing mode`). See [Parameter passing modes](https://www.kairolang.org/docs/language/functions-parameter-modes/).

### The allocation attributes

Each allocation attribute is an expression attribute, and none needs an import. `@create` and `@try_create` allocate a block for the object and build it there; the others stand for a builtin allocation function, which is not called by name; the table says what each one does. Every form takes `in: A` to name the allocator; without it the allocator in effect is used (the innermost open [scoped allocator](https://www.kairolang.org/docs/language/allocators/#scoped-allocator), else the global one).

| Attribute | Without `in:` | With `in: A` |
|---|---|---|
| `@create Box(1)`, `@create P { x: 1 }`: `*Box` | builds the object in a block from the allocator in effect | builds it in a block from `A` |
| `@try_create Box(1)`: `*Box`, raises `AllocError` | the same, raising instead of the out-of-memory hook | the same, from `A` |
| `@destroy p`, `@destroy(p)` | destroys the object and frees its block, from the allocator in effect | the same, from `A` |
| `@alloc Box`: `Uninitialized<Box>?` | uninitialized storage for one `Box`, from the allocator in effect | the same, from `A` |
| `@alloc(count: n) Box`: `UninitializedSlice<Box>?` | storage for `n` objects from the allocator in effect | storage for `n` objects from `A` |
| `@alloc(size: n, align: 8)` | `n` bytes at alignment 8, from the allocator in effect | the same, from `A` |
| `@alloc_zeroed(size: n, align: 8)` | `n` zeroed bytes at alignment 8, from the allocator in effect | the same, from `A` |
| `@free p` | frees the storage of `p`, from the allocator in effect | the same, from `A` |
| `@free(size: n, align: 8) p` | frees the `n`-byte block `p` points at, from the allocator in effect | the same, from `A` |
| `@resize(size: old, new_size: n, align: 8) p` | resizes the block to `new_size` bytes, moving it if it must | the same, from `A` |
| `@resize_in_place(size: old, new_size: n, align: 8) p`: `bool` | resizes the block without moving it; `false` if it cannot | the same, from `A` |

`@free p` takes a `*T`, an `Uninitialized<T>` or an `UninitializedSlice<T>`. `size:` and `align:` describe the block as it is; `new_size:` is the size asked for.

`@create T(args)` builds `T(args)` in the block it allocates, so the arguments bind to T's constructor exactly as in a direct `T(args)`: an `@inout` parameter takes the caller's object (`@create Holder(&b)`), a move-only argument is handed over once and destroyed once, and a value that cannot be passed to `T(args)` cannot be passed to `@create T(args)`. `@create T { field: value }` builds the initializer in the block itself, so its value is never moved from a temporary. Two forms have no constructor call: `@create T(v)` where `v` is already a `T` builds `v` in the block as `var x: T = v` takes it: a copyable value is copied, a move-only local or parameter is moved (a later read is SC052E), and a temporary is built there directly, which is how an enum value or a class with no constructor taking a `T` is put on the heap, and a primitive converts its one value as `as` does (`@create i64(5)`). The block is allocated after every argument or field value that can panic has run, so one that panics leaves no block behind.

`@create unsafe T(args)` builds with the constructor a direct `unsafe T(args)` selects. The `unsafe` is written once, directly on the construction: `@create unsafe (T(args))` is SC364E. `@try_create unsafe T(args)` and `@cxx::new unsafe T(args)` select the constructor the same way.

The allocation attributes have no function form. A call of `create<T>(args)`, `create_in<T, A>(args)`, `try_create<T>(args)`, `try_create_in<T, A>(args)`, `create_slice<T>(n)` or `create_slice_in<T, A>(n)` is an error, with a fix-it that writes the attribute (`@create T(args)`, `@create(in: A) T(args)`, `@try_create T(args)`, `@alloc(count: n) T`, ...).

The operand follows on the same line. `@create` and `@try_create` take a construction, a call of the type or an initializer. An enum variant's initializer counts: `@create Node::Number { v: 4 }` builds the variant in the allocated block and gives a `*Node`, the same as `@create Node(Node::Number { v: 4 })`. A generic enum is named with its arguments: `@create Opt<i64>::Some { v: 5 }` gives a `*Opt<i64>`. A variant path anywhere else in a type position is still not a type (`Wrap<Node::Number>`). `@alloc` takes a type; `@destroy` and `@free` take one pointer. `@create` with no operand is S052E. A pointer, array or tuple type is not a name, so it is given one with `type` first (`@create [T](...)` is SC364E); a primitive is accepted (`@alloc(count: n) u8`).

An attribute takes no generic arguments. `@create<T>(args)` is SC364E (`'@create' takes no generic arguments`) with a fix-it to `@create T(args)`, and `@destroy<T>(p)` is SC364E with a fix-it to `@destroy(p)`. A type argument belongs to the type: `@create Box<i32>(1)`. An operand the form cannot take is SC364E, and an argument list it does not take is SC365E (a missing, unknown or repeated keyword, a positional argument, a combination no form has, an `in:` that is not a type).

```kairo
class Config {
    pub var port: i32
    pub fn Config(self, port: i32) { self.port = port }
}

fn main() -> i32 {
    var *cfg = @create Config(8080)
    var p = cfg->port
    @destroy cfg
    return p - 8000
}
```

An explicit allocator:

```kairo
import builtin::base::alloc::*

class Counting {
    pub static fn alloc(size: usize, align: usize) -> unsafe *u8 { return System::alloc(size, align) }
    pub static fn free(ptr: unsafe *u8, size: usize, align: usize) { System::free(ptr, size, align) }
    static fn resize(ptr: unsafe *u8, o: usize, nn: usize, align: usize) -> bool { return nn <= o }
    static fn realloc(ptr: unsafe *u8, o: usize, nn: usize, align: usize) -> unsafe *u8 { return realloc_by_copy<Counting>(ptr, o, nn, align) }
    static fn alloc_zeroed(size: usize, align: usize) -> unsafe *u8 { return System::alloc_zeroed(size, align) }
}

class Box {
    pub var v: i32
    fn Box(self, v: i32) { self.v = v }
}

fn main() -> i32 {
    var *a = @create(in: Counting) Box(1)
    var *b = try @try_create(in: Counting) Box(2) catch e: AllocError => a   // Counting is out of memory
    var r = a->v + b->v
    @destroy(in: Counting) a
    return r
}
```

`@create` is fatal when memory runs out. `@try_create` follows the [`X` and `try_X` rule](https://www.kairolang.org/docs/library/core/string/#fromstr): it returns the object, or raises `AllocError` with nothing constructed. `AllocError` is a builtin name and carries the request: `size()`, `align()`, and the message `allocation failed: N bytes at alignment A`.

`@resize_in_place` resizes a block without moving it and gives `true` on success. Where the block cannot grow in place it gives `false`, and the block is left as it was.

```kairo
import std::io

class Box {
    pub var v: i32
    pub fn Box(self, v: i32) { self.v = v }
}

fn main() -> i32 {
    var *a = @create Box(1)
    try {
        var *c = @try_create Box(3)
        io::println(f"{c->v}")
        @destroy c
    } catch e: AllocError {
        io::println(f"{e.size()} {e.align()}")
    }
    var unsafe *p = @alloc(size: 64, align: 8)
    var shrunk = @resize_in_place(size: 64, new_size: 32, align: 8) p
    var left: usize = 64
    if shrunk {
        left = 32
        io::println("shrunk in place")
    } else {
        io::println("the block stayed as it was")
    }
    @free(size: left, align: 8) p
    @destroy a
    return 0
}
```
`@resize_in_place` is the `bool` form (code written for 0.2 renames `@try_resize` to it), and `@try_create` raises `AllocError` instead of returning null.

See [Heap Allocation](https://www.kairolang.org/docs/language/pointers/#heap-allocation) and [Allocators](https://www.kairolang.org/docs/language/allocators/).

### `@allocator`

`@allocator(A)` takes one argument, the allocator type, and goes on a function, a block, a class or a struct.

On a **function** or a **block**, a scope of `A` opens at the start and closes on every exit (a `return`, the end of the block, a `break` or `continue` out of it, a panic). Everything allocated in the body through the allocator in effect comes from `A`. `A` must be a `ScopedFullAllocator`: the five static allocator functions plus `enter`, `leave` and `range`. Several attributes on one node open one scope each; the last one written is the innermost.

```kairo
import builtin::base::alloc::*

static buf_a: [u8; 4096]
static buf_a_at: usize = 0
class ArenaA {
    pub static fn alloc(size: usize, align: usize) -> unsafe *u8 { var p = (buf_a_at + align - 1) / align * align; buf_a_at = p + size; unsafe { return (&buf_a[0] as unsafe *u8) + p } }
    pub static fn free(ptr: unsafe *u8, size: usize, align: usize) { }
    pub static fn resize(ptr: unsafe *u8, o: usize, n: usize, align: usize) -> bool { return n <= o }
    pub static fn realloc(ptr: unsafe *u8, o: usize, n: usize, align: usize) -> unsafe *u8 { return realloc_by_copy<ArenaA>(ptr, o, n, align) }
    pub static fn alloc_zeroed(size: usize, align: usize) -> unsafe *u8 { return ArenaA::alloc(size, align) }
    pub static fn enter() -> usize { return buf_a_at }
    pub static fn leave(m: usize) { buf_a_at = m }
    pub static fn range() -> (unsafe *u8, unsafe *u8) { unsafe { return (&buf_a[0] as unsafe *u8, (&buf_a[0] as unsafe *u8) + 4096) } }
}

static buf_b: [u8; 4096]
static buf_b_at: usize = 0
class ArenaB {
    pub static fn alloc(size: usize, align: usize) -> unsafe *u8 { var p = (buf_b_at + align - 1) / align * align; buf_b_at = p + size; unsafe { return (&buf_b[0] as unsafe *u8) + p } }
    pub static fn free(ptr: unsafe *u8, size: usize, align: usize) { }
    pub static fn resize(ptr: unsafe *u8, o: usize, n: usize, align: usize) -> bool { return n <= o }
    pub static fn realloc(ptr: unsafe *u8, o: usize, n: usize, align: usize) -> unsafe *u8 { return realloc_by_copy<ArenaB>(ptr, o, n, align) }
    pub static fn alloc_zeroed(size: usize, align: usize) -> unsafe *u8 { return ArenaB::alloc(size, align) }
    pub static fn enter() -> usize { return buf_b_at }
    pub static fn leave(m: usize) { buf_b_at = m }
    pub static fn range() -> (unsafe *u8, unsafe *u8) { unsafe { return (&buf_b[0] as unsafe *u8, (&buf_b[0] as unsafe *u8) + 4096) } }
}

class Node {
    pub var v: i64
    fn Node(self, v: i64) { self.v = v }
}

@allocator(ArenaA)
fn build() -> i64 {
    var *n = @create Node(1i64)      // from ArenaA
    return n->v
}

fn work() -> i64 {
    var total: i64 = 0
    @allocator(ArenaB) {
        var *n = @create Node(2i64)  // from ArenaB
        total = n->v
        @destroy n
    }                                // the scope closes here
    return total
}

fn main() -> i32 { return (build() + work()) as i32 }
```

An expression-bodied function needs a written return type (`fn size() -> usize = 4`), because the scope opens in a block body and a block body does not infer the return type.

On a **class** or **struct**, each object owns an arena of `A`, and every method of the type allocates from it: the constructors, the destructor's body, operators, `const`, generic and out-of-line methods, and the methods of an `extend` of the type. A static method does not. The arena is freed when the object is destroyed. `A` must implement `ArenaAllocator` (see [Allocators](https://www.kairolang.org/docs/language/allocators/#arena-allocators)).

```kairo
@allocator(Arenas)
class Log {
    pub var text:  string
    pub var items: [i32]

    fn add(self, n: i32) {
        self.items.push(n)       // grows inside this object's arena
    }
}
```

- The object holds two hidden fields (16 bytes).
- The type is move-only unless it writes a `@copy` constructor; a copy gets an arena of its own.
- A class that derives from it does not inherit the attribute.
- One attribute per type. On an `extend` it is SC366E: put it on the type.

Errors: SC366E for an attribute with no argument, several arguments, a keyword argument or a non-type argument, for a function with no body, for an expression body with no written return type (a method of an arena type included), for an `extend`, and for a second attribute on one type. SC367E for a `yield` inside a scoped function or block, or in a generator method of an arena type. SC143E where the attribute does not apply at all. An `extend` method of an arena type whose `A` is the type's own generic parameter is SC116E.

A value that owns arena memory and leaves its object by a return or a store to a static is SC368E, with a note where the object's arena is made. A pointer from a function or block scope that visibly outlives it is SC225W. Other routes out of the object are not followed by the check, and what they reach is undefined behaviour.

## Interop

### `@cxx::new` and `@cxx::delete`

C++'s own `new` and `delete`, for memory that belongs to C++. They are expression attributes with a scope: `@cxx::` must be followed by `new` or `delete` (S046E otherwise), and `@cxx` alone is an unknown attribute.

```kairo
fn main() -> i32 {
    var n: i32 = 4
    var unsafe *p = @cxx::new [i32; n]    // C++: new int[n]
    var s: i32 = 0
    for var i: i32 = 0; i < n; ++i {
        unsafe { p[i] = (i + 1) * 10 }
    }
    for var i: i32 = 0; i < n; ++i {
        unsafe { s += p[i] }
    }
    @cxx::delete [] p                     // C++: delete[] p
    return s
}
```

`@cxx::new T(args)` and `@cxx::new [T; n]` give an `unsafe *T`; `@cxx::delete p` and `@cxx::delete [] p` free it. See [C++ memory](https://www.kairolang.org/docs/language/c-cpp-memory/#memory-that-belongs-to-c-cxxnew-and-cxxdelete) for the pairing rules.

### `@export`

`@export("name")` gives a function a C name: the function is also defined as the C function `name`, unmangled, which C code and a linker script can call by that name. On a WebAssembly target the function is also exported from the module under `name`, so JavaScript calls it as `instance.exports.name`.

```kairo
@export("render")
pub fn render(n: i32) -> i32 {
    return n * 2
}
```

```c
int render(int n);       // a C caller's declaration
```

The function keeps its Kairo name and its module path: Kairo code still calls `render` (or `dom::render` from another module), and C++ code that includes the module's header still sees it in its namespace. The C function is added beside it and calls it. Its visibility does not matter: a `priv` function can be exported. The export is in the object file, so a module compiled with `-c` and linked later is exported too.

The exported function must have a C signature:

- a free function with a body, not generic, `eval` or `async`, that cannot panic, and not `main`;
- every parameter passed by value (no `@inout`, `@move` or variadic parameter);
- every parameter and the result a C type: `bool`, an integer of at most 64 bits, `f32`, `f64`, a pointer, an `unsafe fn` pointer or a plain enum. A string, a slice, a nullable, a tuple, a class or a struct is not one: pass a pointer and a length instead.

`name` is one string literal that is a C identifier, and does not begin with `__kairo_`. The errors:

| Error | When |
|---|---|
| SC143E | on anything but a free function (a method, a static member, a variable), on a function with no body, on `main` |
| SC144E | `name` is not one plain string literal, is not a C identifier (the fix-it offers one), or begins with `__kairo_`; or a second `@export` on one function |
| SC369E | the function is generic, `eval` or `async`, can panic, or has a parameter or result that is not a C type or is zero-sized |
| SC370E | another `@export` in the same file has the same name, or an `ffi "c"` function the file defines already has it |

An `ffi "c"` function the file defines already has its own name as its C symbol; `@export` with that same name only adds the WebAssembly export. The same name exported from two files is a duplicate-symbol error at the link.

See [Using Kairo in C++](https://www.kairolang.org/docs/language/c-cpp-exposing/#c-names-export) and, for WebAssembly, [Kairo in the browser](https://www.kairolang.org/docs/toolchain/kairo/#kairo-in-the-browser).

## Tether analysis level

### `@strict` and `@relaxed`

> [!WARNING]
> Tether's design and implementation are specified. It is implemented after the compiler stabilizes, targeted for 0.5.0. These attributes describe that design.

Neither attribute is implemented: the compiler rejects `@strict` and `@relaxed` as unknown attributes (SC145E), with a fix-it that removes them. The table below is the planned meaning.

| Attribute | Effect | Applies to |
|---|---|---|
| `@strict` | Tether analyzes the declaration in strict mode. On a variable, that variable is borrow-checked: one mutable borrow or any number of const borrows, never both, never two mutable. On a class, struct, enum or ADT, every method and field is borrow-checked the same way, so a self-referential `*T` graph such as `class Node { var lhs: *Node; var rhs: *Node }` is rejected and needs a nullable, an owning container or `unsafe` | Any declaration |
| `@relaxed` | Tether analyzes the declaration at the default level: every epoch check, no exclusivity check, and mutable aliasing wherever Tether proves it safe. On a function Tether would lower to `@strict` for C or C++ entry, it states the single-threaded contract and is listed among the build's unchecked assumptions | Any declaration |

Both attributes change how Tether checks the declaration and nothing about how it is called, laid out or compiled. See [Analysis level](https://www.kairolang.org/docs/language/tether-threading/#analysis-level-relaxed-and-strict) for what each level means and when Tether lowers a declaration to `@strict` on its own.

## Other

### `@global_allocator`

`@global_allocator(A)` makes `A` the program's global allocator. It is not an attribute of a declaration: it stands on a line of its own at file scope. Written before a declaration, or inside a function, it is SC139E; a second one in the same file is SC138E.

```kairo
import builtin::base::alloc::*

static n: i32 = 0

class Counting {
    pub static fn alloc(size: usize, align: usize) -> unsafe *u8 { n += 1; return System::alloc(size, align) }
    pub static fn free(ptr: unsafe *u8, size: usize, align: usize) { System::free(ptr, size, align) }
    static fn resize(ptr: unsafe *u8, o: usize, nn: usize, align: usize) -> bool { return nn <= o }
    static fn realloc(ptr: unsafe *u8, o: usize, nn: usize, align: usize) -> unsafe *u8 { return realloc_by_copy<Counting>(ptr, o, nn, align) }
    static fn alloc_zeroed(size: usize, align: usize) -> unsafe *u8 { return System::alloc_zeroed(size, align) }
}

@global_allocator(Counting)

fn main() -> i32 {
    var *p = @create i64(1i64)
    @destroy p
    return n   // 1: the allocation went through Counting
}
```

See [Global allocator](https://www.kairolang.org/docs/language/allocators/#global-allocator) for the allocator interface and the one-per-program rule.

### `@init_priority`

```kairo
fn load() -> i32 { return 7 }

@init_priority(450)
var table = load()      // initialized before every global without the attribute
var plain = load()
```

`@init_priority(N)` stands on a variable at file or module scope that is not `thread` or `eval`, and takes one integer literal. Globals with a lower `N` initialize first; globals without the attribute initialize after all that have it, in the [order the files and imports give](https://www.kairolang.org/docs/language/variables/#initialization-order). A program's `N` is from 401 to 65534. Values below belong to the libraries, which initialize before any of the program's globals; another `N` is [SC395E](https://www.kairolang.org/docs/language/diagnostics/#sc395e-init-priority-out-of-range), and the fix-it writes the nearest value in range. On a local, a field or a function the attribute is SC143E; an argument that is not an integer literal is SC144E.

### `@link_section`

```kairo
@link_section(".fastcode")
fn tick(n: i32) -> i32 { return n + 1 }

@link_section(".boot_table")
var table: [i32; 4] = [1, 2, 3, 4]
```

`@link_section("name")` puts a free function that has a body, or a variable at file or module scope that is not `thread` or `eval`, in the named section of the object file, where a linker script can place it. On ELF and COFF targets the name is a section name. On Apple targets it is a segment and a section separated by a comma, `"__DATA,mydata"`. The argument is one plain string literal of printable characters (SC144E). On a method, a local, a field or a function with no body the attribute is SC143E; to place a method, place a free function that calls it. A section holds functions, read-only data or writable data, not a mix. A constant counts as writable data when its value is computed at start or its type has a destructor. A mix that the compiler sees is SC144E, and so is, on Apple targets, a name that is not a segment and a section.

## Program handlers

```kairo
fn release_cache() -> bool { return false }   // the program's own helpers
fn halt() -> ! { while true {} }

@handler(oom)
fn on_oom(size: usize, align: usize) -> bool {
    return release_cache()      // true: the allocation is tried again
}

@handler(crash)
fn on_crash(msg: *const u8, len: usize, code: i32) -> ! {
    halt()
}

@handler(signal)
fn on_signal(msg: *const u8, len: usize, signal: i32) -> ! {
    halt()
}
```

A program has at most one of each (a second is SC390E). The signatures are fixed; another one is SC389E. `@handler(oom)` may also be declared `-> !`. Without an `@handler(oom)` a failed allocation crashes as before, and the optimizer still removes unused allocations; with one, a failed allocation retries.

A handler must not recurse or allocate, and neither may any Kairo function it calls; the compiler reports either as SC391E. A call to a C function, a function value or a virtual function cannot be checked and is SC391W, which `@no_warn(SC391W)` on the handler turns off.

On a target with no operating system, a program that can crash needs a crash handler, and one that can run out of memory an out-of-memory handler. On UEFI and on x86, aarch64 and riscv64 with no operating system the os layer supplies both, `--freestanding` included: a crash writes its message to the firmware console or a serial port, linked only when the program uses it, and a program whose entry point can crash, raise a signal or run out of memory without defining the handler gets a warning that the default runs (SC392W). A handler the program defines replaces the default. A target with no os layer (32-bit Arm with no operating system), and a build with neither it nor the builtin library (`--no-oslib --no-builtins`), has no default: the program must define a `@handler(crash)`, and one that can run out of memory a `@handler(oom)` (SC392E; the fix-it adds a stub). A hosted triple built with `--freestanding` keeps the default and gets the warning, and needs the handler when those two flags are given too. `--freestanding` keeps the os layer's start code, which installs the fault vectors, so a CPU fault reaches a `@handler(signal)` as it does without the flag. A thread's stack overflow on these targets (a canary hit or a guard page) reaches the program's `@handler(signal)` with SIGSEGV, or its `@handler(crash)` with the message `kairo: stack overflow on thread <id>`, as a CPU fault does. An image that enters at its own `--entry` gets no start code: on UEFI aarch64 and loongarch64, where the crash default is a silent trap, it needs a `@handler(crash)` (SC392E). Hosted targets need no handler; there a program with a `@handler(signal)` also gets the fatal signals the system raises (SIGSEGV, SIGBUS, SIGFPE, SIGILL, a stack overflow included).

A program compiled in parts states that a handler exists with `-D__KAIRO_OOM_HANDLER_SET__`, `-D__KAIRO_CRASH_HANDLER_SET__` or `-D__KAIRO_SIGNAL_HANDLER_SET__` on every part, and C++ code sees the handlers as the C functions `kairo_oom_handler`, `kairo_crash_handler` and `kairo_signal_handler`.

## See also

- [Attributes](https://www.kairolang.org/docs/language/attributes/)
- [Built-in Macros](https://www.kairolang.org/docs/language/macros-builtin/)
- [Intrinsics](https://www.kairolang.org/docs/library/core/intrinsics/)
- [Diagnostics](https://www.kairolang.org/docs/language/diagnostics/)
