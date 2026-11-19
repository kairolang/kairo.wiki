
# Built-in Attributes

A built-in attribute is one the compiler handles itself, with no `macro @name` definition behind it. Each is written `@name` or `@name(args)` before the declaration, statement or expression it applies to, and an attribute that is not on this page is an error (see [Unknown and misplaced attributes](/docs/language/attributes/#unknown-and-misplaced-attributes)). For defining your own attributes, see [Attributes](/docs/language/attributes/).

## Summary

| Attribute | Applies to | Arguments | Effect |
|---|---|---|---|
| [`@packed`](#packed-and-align) | class, struct, union | none | Remove padding between members |
| [`@align(N)`](#packed-and-align) | class, struct, union, field, variable | `N`: a power of two | Raise the minimum alignment to `N` bytes |
| [`@relocatable`](#relocatable) | class, struct, union | none | Pass and return the record in registers where its layout allows |
| [`@likely`](#likely-unlikely-and-unpredictable) | `if`, or the `else` after a branch | none | The branch is expected to run |
| [`@unlikely`](#likely-unlikely-and-unpredictable) | `if`, or the `else` after a branch | none | The branch is expected not to run |
| [`@unpredictable`](#likely-unlikely-and-unpredictable) | `if` | none | The condition follows no learnable pattern |
| [`@assume(cond)`](#assume) | a statement of its own | `cond`: a `bool` | The optimizer may take `cond` as true |
| [`@unreachable`](#unreachable) | a branch | none | Reserved: rejected with SC116E |
| [`@deprecated`](#deprecated) | any declaration | none, or one string | A warning at every use |
| [`@no_warn(CODE, ...)`](#no_warn) | any declaration | one or more warning codes | Drop those warnings inside the declaration |
| [`@unwind`](#unwind-and-no_unwind) | function, method | none | Let a C++ exception pass through |
| [`@no_unwind`](#unwind-and-no_unwind) | function, method | none | Keep the function `noexcept`, even under `-funwind` |
| [`@hot_path`](#hot_path-and-cold_path) | function, method | none | Optimize for speed |
| [`@cold_path`](#hot_path-and-cold_path) | function, method | none | Optimize for size, keep out of the way |
| [`@pure`](#pure) | function, method | none | The result depends only on inputs and readable memory |
| [`@no_inline`](#no_inline) | function, method | none | Never inline |
| [`@preserve_most`](#calling-conventions) | `priv` function, method | none | The callee saves nearly every general-purpose register |
| [`@preserve_all`](#calling-conventions) | `priv` function, method | none | As `@preserve_most`, plus floating-point and vector registers |
| [`@preserve_none`](#calling-conventions) | `priv` function, method | none | The callee saves nothing |
| [`@open`](#open) | plain enum | none | The enum may hold any value of its underlying type |
| [`@implicit`](#implicit) | `fn op as` | none | The conversion applies without `as` |
| [`@copy`](#copy-and-move) | constructor | none | The copy constructor |
| [`@move`](#copy-and-move) | constructor, parameter | none | The move constructor; on a parameter, take the argument by move |
| [`@inout`](#inout) | parameter | none | The parameter is the caller's object, written back |
| [`@create`](#create-and-destroy) | expression | none | Allocate and construct a `T` |
| [`@destroy`](#create-and-destroy) | expression | none | Destroy and free what a pointer points at |
| [`@cxx::new`, `@cxx::delete`](#cxxnew-and-cxxdelete) | expression | none | C++'s own `new` and `delete` |
| [`@set_global_allocator(A)`](#set_global_allocator) | a line of its own at file scope | `A`: an allocator type | The program's global allocator is `A` |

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

The layout the compiler computes for `sizeof` and `alignof` in a declaration-scope `eval if` is the same one the generated C++ has, so a branch chosen on a record's size matches the size at run time. A heap allocation of an `@align(N)` type through `create` is N-aligned: it asks the allocator for `alignof T`.

See [Classes](/docs/language/classes/#memory-layout-and-allocation) and [Structures](/docs/language/structures/#memory-layout) for layout details.

### `@relocatable`

`@relocatable` says the record may be moved by copying its bytes, so a record with a destructor or a `@move` / `@copy` constructor is passed and returned the way a plain struct of the same layout is: in registers when it is small enough, where it would otherwise go through memory. A by-value parameter of such a type is destroyed by the function that receives it, not by the caller. It lowers to clang's `[[clang::trivial_abi]]`.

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

`@unpredictable if c { ... }` is the attribute form of the intrinsic [`__builtin_unpredictable(c)`](/docs/library/core/intrinsics/), which returns its `bool` argument. The intrinsic carries the hint only when its call is an `if`'s whole condition; written anywhere else (negated, inside `&&`, stored in a variable), the hint is lost. A const or `@pure` function may call it.

```kairo
fn pick(c: bool) -> i32 {
    @unpredictable if c { return 10 }
    return 20
}
```

On any other statement (`@likely while false { }`) or on a declaration, the error is SC143E: `'@likely' applies only to an 'if' statement`.

See [Control Flow](/docs/language/control-flow/#branch-hints) for branch prediction hints.

### `@assume`

`@assume(cond)` tells the optimizer to take `cond` as true from here on; it is undefined behaviour if `cond` is false. It is not an attribute on anything: it is a statement on its own line.

```kairo
fn half(n: i32) -> i32 {
    @assume(n > 0)
    return n / 2
}
```

Outside an [`unsafe`](/docs/language/unsafe/) block, `@assume` and `__builtin_unreachable()` are a warning ([SC362W](/docs/language/diagnostics/#sc362w-an-unchecked-assumption-outside-unsafe)) from `-O1` up, where the assert is stripped and a false condition is undefined behavior. At `-O0` the condition is asserted and there is no warning. Wrapping the statement in `unsafe` acknowledges the risk:

```kairo
fn f(n: i32) -> i32 {
    @assume(n > 0)             // warning at -O1 and above
    unsafe { @assume(n > 1) }  // acknowledged: no warning
    return n
}
```

### `@unreachable`

`@unreachable` is reserved for a branch that never executes. It is not implemented: it is rejected with [SC116E](/docs/language/diagnostics/#sc116e-a-feature-is-not-yet-supported).

```kairo
fn body(x: i32) -> i32 {
    @unreachable if x == 0 { return 0 }   // error: '@unreachable' is not yet supported
    return 3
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

## Unwinding

### `@unwind` and `@no_unwind`

| Attribute | Description | Applies to |
|---|---|---|
| `@unwind` | Let a C++ exception pass through this function | Functions, methods |
| `@no_unwind` | Keep the function `noexcept`, even under `-funwind` | Functions, methods |

Every Kairo function is `noexcept` in its generated C++ declaration and definition: a C++ exception that reaches a Kairo frame terminates the program (`std::terminate`). `@unwind` removes the `noexcept` from one function, so a C++ exception thrown by a C++ callee unwinds through it to the next frame up. The `-funwind` flag removes it from every Kairo function, closures included; `@no_unwind` keeps it on one function even then. Marking one function both is an error (SC267E), and `@no_unwind` wins.

```kairo
fn add(a: i32, b: i32) -> i32 { return a + b }   // C++: int add(int a, int b) noexcept
@unwind fn relay(x: i32) -> i32 { return x }     // C++: int relay(int x)
@no_unwind fn keep(x: i32) -> i32 { return x }   // C++: int keep(int x) noexcept
```

Writing `@unwind` or `@no_unwind` on any one declaration of a function covers all of them: a [forward declaration](/docs/language/functions-declarations/#forward-declarations), the declaration inside a class, or the [out-of-line definition](/docs/language/classes-out-of-line/).

```kairo
class Counter {
    var n: i32
    @unwind fn get(const self) -> i32     // declared here...
}

fn Counter::get(const self) -> i32 { return self.n }   // ...so this definition is not noexcept either
```

A closure cannot carry `@unwind` yet: written before a closure, it is an expression attribute, which is not supported. A closure follows `-funwind`. On anything but a function the error is SC143E.

See [Exceptions](/docs/language/c-cpp-exceptions/#exceptions) for how C++ exceptions move through Kairo code.

## Function hints

### `@hot_path` and `@cold_path`

| Attribute | Description | C++ | Applies to |
|---|---|---|---|
| `@hot_path` | The function runs often: optimize it for speed and keep it close to other hot code | `[[gnu::hot]]` | Functions, methods |
| `@cold_path` | The function runs rarely (error handling, setup): optimize it for size and keep it out of the way | `[[gnu::cold]]` | Functions, methods |

```kairo
@hot_path fn next(state: *u64) -> u64 { *state = *state * 6364136223846793005 + 1; return *state }
@cold_path fn report_failure(code: i32) { }
```

`@hot_path` together with `@cold_path` on one function is an error (SC147E), and either on something that is not a function (`'@hot_path' applies only to a function`) is SC143E with a fix-it that removes it.

### `@pure`

| Attribute | Description | C++ | Applies to |
|---|---|---|---|
| `@pure` | The function's result depends only on its inputs and memory it can read, and it writes nothing else | `[[gnu::pure]]` | Functions, methods |

```kairo
struct Vec3 { var x: f64; var y: f64; var z: f64 }
@pure fn length_sq(v: *Vec3) -> f64 { return v->x * v->x + v->y * v->y + v->z * v->z }
```

Each hint on this page is a promise to the optimizer, written on the function and checked where the compiler can. `@pure` is checked. The function must return a value, must not be `-> !`, `@unwind`, `virtual` or an interface requirement (an override would not be held to the promise), and its result type must not own memory. In its body the compiler reports (SC200E):

- a write to a global or `static` variable;
- an assignment through a pointer (`*p = x`, `p->field = x`, `p[i] = x`), to a field of `self`, or to an `@inout` parameter;
- a call to anything that is not a const function, another `@pure` function, an `eval fn` or a side-effect-free compiler intrinsic; a user operator is a call too, and a call through a function value or an interface requirement is always an error. The bit intrinsics (`__builtin_ctz`, `__builtin_clz`, `__builtin_popcount`, `__builtin_bswap`, `__builtin_rotl`, `__builtin_rotr`) are side-effect free. `__builtin_copy` is allowed when its destination is the function's own local: its address, an element of a local array, or a field of a local reached by `.`; any other destination is an error;
- making a value that owns memory (a `string`, an f-string, a vector, a local of such a type, a by-value copy of one);
- `assert`, `unwrap!`, an asserting downcast, `delete`, inline C++, `spawn`, `thread` and `await`;
- a `for ... in` loop over anything but a range (`0..n`) or a fixed-size array.

```kairo
static counter: i32 = 0
@pure fn bump() -> i32 { counter += 1; return counter }   // error: 'bump' is @pure, so it cannot write the global 'counter'
@pure fn nothing() { }                                    // error: 'nothing' is @pure but returns no value
```

Reading globals and reading through pointers is allowed; that is the difference between `@pure` and a [const function](/docs/language/functions-declarations/#const-functions), which may read only its own inputs. A `@pure` function whose result changes between calls with the same arguments because something else wrote the memory it reads is fine: the optimizer only merges calls when no write could have happened in between.

By default the compiler also finds the functions that keep the const or `@pure` promise without saying so, by the same rules, and gives them the same C++ attribute, on their declaration in every file that imports them. `-fno-infer-purity` turns this off.

### `@no_inline`

| Attribute | Description | C++ | Applies to |
|---|---|---|---|
| `@no_inline` | Never inline the function: it keeps its own symbol and its own code, as for a benchmark kernel or a rarely taken path kept out of its caller | `__attribute__((noinline))` | Functions, methods |

```kairo
@no_inline fn k(a: i32, b: i32) -> i32 { return a + b }
```

## Calling conventions

| Attribute | Description | C++ | Applies to |
|---|---|---|---|
| `@preserve_most` | The callee saves nearly every general-purpose register: for a rarely taken slow path called from hot integer code | `__attribute__((preserve_most))` | `priv` functions and methods |
| `@preserve_all` | As `@preserve_most`, and the callee also saves the floating-point and vector registers | `__attribute__((preserve_all))` | `priv` functions and methods |
| `@preserve_none` | The callee saves nothing: for tail-call-heavy dispatch, such as an interpreter's opcode handlers | `__attribute__((preserve_none))` | `priv` functions and methods |

```kairo
@preserve_most
priv fn slow(n: usize) -> usize { return n + 1 }

@preserve_all
priv fn slow_fp(x: f64) -> f64 { return x + 1.0 }

@preserve_none
priv fn dispatch(n: usize) -> usize { return n + 2 }
```

At most one per function (two are SC133E), never on a function C or C++ can see, and only on x86-64 and AArch64 (SC137E elsewhere). On anything but a function the error is SC143E. See [Calling conventions](/docs/language/functions-declarations/#calling-conventions) for the rules and the register table.

## Enums

### `@open`

| Attribute | Description | Applies to |
|---|---|---|
| `@open` | The enum may hold any value of its underlying type: no checked `as`, no niche | Plain enums |

A plain enum is closed by default; see [Closed and open enums](/docs/language/enums-plain/#closed-and-open-enums).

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

fn greet(who: string) -> usize { return who.length() }

fn main() -> i32 {
    var n = Name { first: "Ada", last: "Lovelace" }
    return greet(n) as i32   // n as string, applied implicitly
}
```

On any other function the error is SC115E: `'@implicit' applies only to a conversion operator`. See [Implicit `op as`](/docs/language/operator-overloading/#implicit-op-as) for the rules.

## Ownership and lifecycle

### `@copy` and `@move`

| Attribute | Description | Applies to |
|---|---|---|
| `@copy` | The constructor that copies: `@copy fn T(self, const other: Self)` | Constructors |
| `@move` | The constructor that moves: `@move fn T(self, other: Self)` | Constructors |
| `@move x: T` | On a parameter: the argument is taken by move | Parameters |

`@copy` or `@move` on a function that is not a constructor (no `self`, or a free function) is an error (SC143E). A `@move` constructor of a class with a destructor must leave its source empty; one that only reads `other` warns (SC001W), since C++ containers destroy the moved-from source.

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

On a type the error is SC143E (`'@copy' applies only to a copy or move constructor`). The transfer constructor's rules, and the parameter form of `@move`, are in [Classes: lifecycle](/docs/language/classes-lifecycle/#attribute-syntax) and [Parameter modes](/docs/language/functions-parameter-modes/).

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

Anywhere else (`var y: @inout i32`, `var @inout z: i32`) is S069E; before a function it is SC143E (`'@inout' is a parameter passing mode`). See [Parameter passing modes](/docs/language/functions-parameter-modes/).

### `@create` and `@destroy`

| Attribute | Description | Applies to |
|---|---|---|
| `@create T(args)` | Allocate and construct a `T`: sugar for `create<T>(args)` | Expressions |
| `@destroy p` | Destroy and free what `p` points at: sugar for `destroy(p)` | Expressions |

Both are expression attributes: the operand follows on the same line, and the allocator in effect at that point is used. `@create` with no operand is S052E.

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

See [Heap Allocation](/docs/language/pointers/#heap-allocation) and [Allocators](/docs/language/allocators/).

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

`@cxx::new T(args)` and `@cxx::new [T; n]` give an `unsafe *T`; `@cxx::delete p` and `@cxx::delete [] p` free it. See [C++ memory](/docs/language/c-cpp-memory/#memory-that-belongs-to-c-cxxnew-and-cxxdelete) for the pairing rules.

## Other

### `@set_global_allocator`

`@set_global_allocator(A)` makes `A` the program's global allocator. It is not an attribute of a declaration: it stands on a line of its own at file scope. Written before a declaration, or inside a function, it is SC139E; a second one in the same file is SC138E.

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

@set_global_allocator(Counting)

fn main() -> i32 {
    var *p = create<i64>(1i64)
    destroy<i64>(p)
    return n   // 1: the allocation went through Counting
}
```

See [Global allocator](/docs/language/allocators/#global-allocator) for the allocator interface and the one-per-program rule.

## See also

- [Attributes](/docs/language/attributes/)
- [Built-in Macros](/docs/language/macros-builtin/)
- [Intrinsics](/docs/library/core/intrinsics/)
- [Diagnostics](/docs/language/diagnostics/)
