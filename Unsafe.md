
# Unsafe

The `unsafe` keyword appears in these contexts in Kairo:

| Context | Meaning |
|---|---|
| `unsafe { ... }` | Block that suspends Tether tracking |
| `unsafe e` | The same unsafe context for one expression |
| `unsafe &x` | The address of `x` as a raw pointer |
| `unsafe *T` | Raw pointer type with no compiler tracking |
| `fn foo() unsafe -> T` | A function whose body is an unsafe context |

An unsafe context is an `unsafe` block, the expression prefix `unsafe e`, or the body of an unsafe function. An `unsafe` block does not make all pointers raw, and a raw pointer does not require an `unsafe` block to use.

---

## Unsafe Blocks

An `unsafe { ... }` block suspends [Tether](https://www.kairolang.org/docs/language/tether/) for all operations within its scope. Inside an unsafe block:

- Tether does not track pointer lifetimes or provenance
- Tether does not insert automatic destructors or smart pointer promotions
- `forget!()` is available to permanently drop pointers from Tether tracking

`unsafe &x`, the address of a safe binding as a raw pointer, needs no unsafe context: it is allowed anywhere.

```kairo
var *x = @create i32(42)   // Tether-tracked safe pointer

unsafe {
    forget!(x)                  // drop x from Tether tracking
    c_function(x as unsafe *i32)  // pass to C++ which will free it
}

// x is no longer tracked Tether will not auto-free it
```

### `unsafe` as an expression

In expression position, `unsafe` followed by an expression makes that expression an unsafe context, as an `unsafe` block does for its statements. It does nothing else: it does not change which function a call reaches or the type of any argument.

The prefix binds like a unary operator. It covers one operand together with its calls, member accesses and indexing, so `unsafe f(x)` covers the call and its arguments. A cast or a binary operator needs parentheses, `unsafe (e)`:

```kairo
ffi "c++" import "my_code.hh"   // void add_one(int* p);

fn main() {
    var x = 41
    var *p = &x

    unsafe add_one(p as unsafe *i32)          // the prefix covers the call and its arguments
    var unsafe *q = unsafe (p as unsafe *i32) // a cast or a binary operator needs the parentheses
    // var unsafe *r = unsafe p as unsafe *i32  // error: the prefix covers only 'p' (SC023E)
}
```

`unsafe { e }` in expression position reads as a one-element set literal and is an error ([S073E](https://www.kairolang.org/docs/language/diagnostics/#s073e-unsafe--e--in-an-expression)) with a fix-it to `unsafe (e)`. The statement block `unsafe { ... }` is unchanged:

```kairo
var a = unsafe (1 + 2)   // expression form
unsafe { a = 5 }         // statement block
```

### When unsafe blocks are required

An unsafe context is required for operations the compiler cannot check, such as a cast to or from a raw pointer (`p as unsafe *T`; SC023E otherwise). Passing a raw pointer to a [C/C++ function](https://www.kairolang.org/docs/language/c-cpp-calling/#pointers-and-references) does not need one by itself; making the pointer with a cast does:

```kairo
ffi "c++" import "native.hh";

fn main() {
    var *data = @create i32(100)

    unsafe {
        forget!(data)
        native_take_ownership(data as unsafe *i32)
    }
}
```

An [`inline "asm"`](https://www.kairolang.org/docs/language/c-cpp/) block is also only allowed inside an `unsafe` block or an unsafe function; anywhere else it is an error (SC296E) with a fix-it that wraps it. Code generation does not emit `inline "asm"` yet: a program containing one stops with an internal compiler error (see [Calling C/C++](https://www.kairolang.org/docs/language/c-cpp-calling/)).

### When unsafe blocks are NOT required

Calling a C/C++ function does not by itself require an `unsafe` block, whatever its parameter types:

| C++ parameter type | Requires `unsafe` block |
|---|---|
| Value types (`int`, `float`, structs by value) | No |
| References (`T&`, `const T&`) | No |
| Move references (`T&&`) | No |
| `std::unique_ptr<T>` | No |
| `std::shared_ptr<T>` | No |
| `std::weak_ptr<T>` | No |
| Raw pointers (`T*`, `void*`) | No: `unsafe &x` makes the argument anywhere; a cast such as `p as unsafe *T` needs an unsafe context |

C++ smart pointers are imported class templates (`cxx::std::unique_ptr<i32>` is the C++ type itself), and `.get()` returns an `unsafe *T`. They are not mapped to Kairo pointer types: that mapping is part of [Tether](https://www.kairolang.org/docs/language/tether-internals/#cc-interop), which is not in this release (see the [coverage matrix](https://www.kairolang.org/docs/language/c-cpp/#coverage-matrix)).

See [C/C++ Interop](https://www.kairolang.org/docs/language/c-cpp/) for the full FFI model.

---

## Forget

`forget!()` is a [compiler intrinsic](https://www.kairolang.org/docs/language/macros-builtin/#compiler-intrinsic-macros) that permanently removes a pointer from Tether tracking. It is only valid inside an `unsafe` block:

```kairo
var *ptr = @create Config(8080)

unsafe {
    forget!(ptr)   // Tether stops tracking ptr
    // ptr is now the caller's responsibility
}

// Tether will not auto-free ptr if nothing else frees it, this is a memory leak
```

The primary use case is [transferring ownership to C++ code](https://www.kairolang.org/docs/language/c-cpp-memory/) that will manage the pointer's lifetime:

```kairo
ffi "c++" import "engine.hh";

fn init_engine() {
    var *cfg = @create EngineConfig(defaults())

    unsafe {
        forget!(cfg)
        engine_init(cfg as unsafe *EngineConfig)
        // C++ engine now owns the allocation and will free it on shutdown
    }
}
```

> [!CAUTION]
> `forget!()` does not free memory it tells Tether to stop tracking the pointer. If the pointer is not freed by other means (C++ code, manual `std::free()`, etc.), the memory leaks. On Linux, do not pass a Kairo block of 128 KiB or more to C's `free` or `realloc` ([Sharing the heap with C and C++](https://www.kairolang.org/docs/language/allocators/#sharing-the-heap-with-c-and-c)); hand it back to Kairo to free. Use `forget!()` only when transferring ownership across the FFI boundary.

---

## Raw Pointers (`unsafe *T`)

`unsafe *T` declares a pointer with no Tether tracking, no null checks, and no bounds checks. It is the Kairo equivalent of a raw C/C++ pointer:

```kairo
var raw: unsafe *i32 = unsafe &some_value
*raw = 42   // no null check UB if null
```

Raw pointers do not require an `unsafe` block to dereference or use. The `unsafe` is part of the type itself by declaring the pointer as `unsafe *T`, the programmer has already opted out of safety for that pointer.

```kairo
var buf: unsafe *u8 = unsafe std::alloc<u8>(1024)
buf[0] = 0xFF      // no bounds check
buf[100] = 0x00    // no bounds check UB if out of allocation
unsafe std::free(buf)
```

See [Pointers](https://www.kairolang.org/docs/language/pointers/#raw-pointers-unsafe-t) for the full pointer model.

---

### Type punning

Reading or writing through an `unsafe *T` whose `T` is an integer wider than a byte or a floating-point type is defined even when the memory holds another type: such a pointer may alias any object. A safe `*T` keeps the usual rule (it points to a `T`).

## Unsafe Functions

The `unsafe` modifier after a function's parameters makes its whole body an unsafe context, as if it were wrapped in an `unsafe` block. A call to an unsafe function is written like any other call: it needs no `unsafe` at the call site.

```kairo
import std::io

fn as_raw(p: *i32) unsafe -> unsafe *i32 {
    return p as unsafe *i32     // allowed: the body is an unsafe context
}

fn main() {
    var x = 41
    var unsafe *r = as_raw(&x)  // called like any other function
    *r = 42
    io::println(f"x = {x}")     // x = 42
}
```

An unsafe function whose parameter types differ from every other overload's is an ordinary overload, and `unsafe` before a call does not choose between overloads ([`unsafe` as an expression](#unsafe-as-an-expression)).

> [!NOTE]
> **Not yet: an unsafe overload beside a safe one.** In the design, `unsafe` on a function puts it in a separate overload namespace: a safe and an unsafe function with the same parameter types coexist, the unsafe one may give up semantic guarantees of the safe one (stability, ordering, precision), and `unsafe sort(x)` selects it. The compiler does not implement this. The pair below is one function declared twice with different qualifiers: R039E (`'sort' redeclared with a different 'unsafe' qualifier`) and R029E for free functions, R041E for methods.
>
> ```kairo
> fn sort(data: [i32]) -> [i32] { /* stable */ }
> fn sort(data: [i32]) unsafe -> [i32] { /* unstable */ }   // error: R039E
> ```

### Modifier restrictions

`unsafe` combines with every other function modifier:

| Combination | Valid |
|---|---|
| `unsafe` + `const` | Yes: `fn f(...) const unsafe` (either order) on a free function, `fn m(const self) unsafe` on a method |
| `unsafe` + `eval` | Yes |
| `unsafe` + `async` | Yes |
| `unsafe` + `panic` | Yes |
| `unsafe` + `inline` | Yes |
| `unsafe` + `volatile` | Yes |

See [Functions](https://www.kairolang.org/docs/language/functions-declarations/#modifier-compatibility) for the full modifier compatibility table.

---

## The Safety Boundary

Kairo's safety model has a clear boundary:

**Inside normal code:** Tether tracks all pointer lifetimes and proves every safe dereference sound. `*T` is non-null by construction, so its dereference needs no check; a [`*T?`](https://www.kairolang.org/docs/language/nullables/#pointers-and-nullability) must be unwrapped or proven non-null. Where a proof is missing, the response depends on the clause (see the [Residual Table](https://www.kairolang.org/docs/language/tether-proof-model/#the-residual-table)): bounds and epoch residuals get a runtime check in both modes, while nullability and ownership residuals are transformed in debug (null guard, [smart pointer promotion](https://www.kairolang.org/docs/language/tether-promotion/)) and are hard errors in release. Everything else is a compile error. Memory safety is the compiler's responsibility.

**Inside `unsafe { }` blocks:** Tether is suspended. The programmer is responsible for pointer lifetimes, null safety, and deallocation. The compiler trusts the programmer.

**With `unsafe *T` pointers:** No tracking regardless of whether the code is inside an `unsafe` block. The pointer is permanently untracked by its type.

**Inside an `unsafe` function:** the body is an unsafe context, as inside `unsafe { }`.

```
                    Memory safe?    Tether tracked?    Who manages lifetime?
Normal code         Yes             Yes             Compiler (Tether)
unsafe { }          Programmer      No              Programmer
unsafe *T           Programmer      No              Programmer
```

---

## Common Patterns

### FFI ownership transfer

```kairo
ffi "c++" import "lib.hh";

fn send_to_native(data: Config) {
    var *ptr = @create Config(data)

    unsafe {
        forget!(ptr)
        native_take_ownership(ptr as unsafe *Config)
    }
}
```

### Custom allocator

```kairo
fn allocate_aligned(size: usize, align: usize) -> unsafe *void {
    var raw: unsafe *void = unsafe std::aligned_alloc(align, size)
    return raw
}
```

### Interfacing with hardware registers

```kairo
fn write_register(addr: usize, value: u32) {
    unsafe {
        var unsafe *reg = addr as unsafe *u32   // integer-to-pointer cast fabricates provenance
        *reg = value
    }
}
```

---

## Summary

```kairo
// Unsafe block suspends Tether
var *ptr = @create i32(42)
unsafe {
    forget!(ptr)
    c_function(ptr as unsafe *i32)
}

// Raw pointer no tracking by type
var raw: unsafe *i32 = unsafe &some_value
*raw = 100   // no null check

// Unsafe function: its body is an unsafe context
fn as_raw(p: *i32) unsafe -> unsafe *i32 { return p as unsafe *i32 }

// Unsafe expression: one operand, here a call and its arguments
var n = 7
var *np = &n
unsafe c_function(np as unsafe *i32)

// forget!() drop pointer from Tether
var *data = @create Buffer(1024)
unsafe {
    forget!(data)
    // data is no longer tracked manual management required
}
```

## See also

- [C & C++ Interoperability](https://www.kairolang.org/docs/language/c-cpp/)
- [Inline ASM](https://www.kairolang.org/docs/language/c-cpp-calling/#inline-asm)
- [Pointers and References across the FFI boundary](https://www.kairolang.org/docs/language/c-cpp-calling/#pointers-and-references)
- [Pointers](https://www.kairolang.org/docs/language/pointers/)
- [Tether](https://www.kairolang.org/docs/language/tether/)
- [Ownership](https://www.kairolang.org/docs/language/ownership/)
- [Function Overloading](https://www.kairolang.org/docs/language/functions-overloading/#unsafe-overloads)
- [Allocators & Ownership](https://www.kairolang.org/docs/language/c-cpp-memory/)
