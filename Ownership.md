
# Ownership

> [!WARNING]
> Use after move is already an error (SC052E): see [Moves](https://www.kairolang.org/docs/language/moves/). Without Tether, the compiler also reports some escapes: the address of a local, or a closure that captures one by pointer, returned or stored where it outlives the local (SC484E). The pointer-aliasing half of the ownership model is enforced by [Tether](https://www.kairolang.org/docs/language/tether/), whose design and implementation are specified: it is implemented after the compiler stabilizes, targeted for 0.5.0. This page describes that design. See [Tether](https://www.kairolang.org/docs/language/tether/) for the details.

Kairo's ownership model governs how values are created, transferred, borrowed, and destroyed. It works in conjunction with [Tether](https://www.kairolang.org/docs/language/tether/) to provide memory safety without lifetime annotations and without a separate reference type.

The model has two parts: **transfer semantics** (how values move between bindings) and **pointer aliasing** (how multiple pointers to the same value interact). Transfer semantics are determined by the type's lifecycle category. Pointer aliasing is tracked by Tether at compile time.

> [!NOTE]
> This page covers *who owns a value and when it dies*. It does not cover the safety of individual pointer *accesses* (bounds, use-after-free, null, data races) those are dereference obligations discharged by Tether's proof engine, described in [Tether The Dereference Obligation](https://www.kairolang.org/docs/language/tether-proof-model/#the-dereference-obligation). The distinction matters: ownership and escape violations are resolved by a *hard error that shows the fix*, or under `-ftether-writes` by *transforming the compiled program*, never by a runtime check. Access violations may fall back to a runtime check. A hard error with no fix is one that no ownership transformation can rescue: see [Tether The Residual Table](https://www.kairolang.org/docs/language/tether-proof-model/#the-residual-table) for the full classification.

---

## Transfer Semantics

Every type in Kairo has a lifecycle category that determines what happens when a value is assigned to a new binding, passed to a function, or returned. The category is set by which transfer constructor the type defines. See [Classes Lifecycle Categories](https://www.kairolang.org/docs/language/classes-lifecycle/#lifecycle-categories) for the declaration syntax.

### COPY types

A type with a `@copy` transfer constructor (explicit or implicit) is copyable. Assignment produces an independent copy both the source and destination are live after the assignment:

```kairo
class Buffer {
    var data: [i32]

    fn Buffer(self) = default

    @copy
    fn Buffer(self, const other: Self) { self.data = other.data.copy() }
}

var a = Buffer()
var b = a          // copy: a and b are independent
b.data.push(42)
a.data.size()       // 0 a is unaffected
```

Tether may **elide a copy into a move** when it proves the source is not used after the transfer and the elision is unobservable. This is a pure optimization with no observable semantic difference. Tether does not elide when the destructor has timing-sensitive side effects see [Tether Copy Elision](https://www.kairolang.org/docs/language/tether/#copy-elision) for the exact rule.

The programmer does not opt into or control copy elision. Tether applies it when safe.

### MOVE types

A type with a `@move` transfer constructor can only be moved. MOVE types represent unique ownership of a resource. Moving transfers ownership without duplicating the underlying resource, preventing double destruction and expensive deep copies. Assignment transfers ownership the source is invalidated and cannot be used:

```kairo
class UniqueFile {
    var handle: i32

    fn UniqueFile(self) = default

    @move
    fn UniqueFile(self, other: Self) = default
}

var a = UniqueFile()
var b = a              // move: ownership transfers to b
// a is invalidated any use after this line is a compile error

a.handle               // compile error: a has been moved
b.handle               // ok: b owns the value
```

What the compiler checks about moves, and what a moved-from object is, are on [Moves](https://www.kairolang.org/docs/language/moves/).

A type cannot define both `@copy` and `@move` (unless both are `= delete`) pick one. A type with neither takes the weakest category its bases and fields allow: COPY if all of them are, MOVE if any is move-only, NON_TRANSFER if any cannot be transferred. Its members are compiler-generated to match.

### NON_TRANSFER types

A type with a deleted transfer constructor (`@copy ... = delete`, `@move ... = delete`, or both) cannot be assigned, copied, or moved. The auto-derived `op =` is also `= delete`d as a consequence there is no transfer constructor for it to be generated from. These are scope-bound values: they live and die in the scope where they are created:

```kairo
class ScopeLock {
    fn ScopeLock(self) = default

    @copy fn ScopeLock(self, const other: Self) = delete
    @move fn ScopeLock(self, other: Self) = delete
}

var lock = ScopeLock()
// var copy = lock      // compile error: copy deleted
// var moved = lock     // compile error: move deleted
// lock = ScopeLock()   // compile error: op = is deleted
// lock lives until end of scope, then destructor runs
```

> [!NOTE]
> `NON_TRANSFER` types have a specific restriction under threading: they cannot be transfer-captured into a spawned task (there is nothing to transfer), and may only be shared read-only by address. See [Tether Threading](https://www.kairolang.org/docs/language/tether-threading/#threading).

### Structs

Structs have value semantics, and a struct is its fields: assignment copies or moves each field, and destruction destroys each field, with no code of the struct's own (`@copy`, `@move` and `op finally` are S110E in a struct). A struct of plain fields copies as its bytes; one holding a `string` moves like it.

```kairo
struct Point { var x: f64; var y: f64 }

var a = Point { x: 1.0, y: 2.0 }
var b = a      // memcpy always, unconditionally
b.x = 9.0
a.x            // 1.0 independent copy
```

See [Structures](https://www.kairolang.org/docs/language/structures/#copy-move-and-destruction).

---

## Function Parameters

Function parameters follow the same transfer rules as assignment. Passing a COPY type copies it. Passing a MOVE type moves it the caller cannot use the value after the call:

```kairo
class UniqueFile {
    var handle: i32

    fn UniqueFile(self) = default

    @move
    fn UniqueFile(self, other: Self) = default
}

fn consume(file: UniqueFile) {
    // file is owned by consume
}

var f = UniqueFile()
consume(f)
// f is invalidated moved into consume
f.handle       // compile error: f has been moved
```

```kairo
fn inspect(buf: Buffer) {
    // buf is an independent copy
}

var b = Buffer()
inspect(b)
b.data.size()   // ok: b is still live, inspect got a copy
```

To let a callee write to the caller's object, or to take ownership of a generic argument, use the `@inout` and `@move` parameter modes. See [Parameter passing modes](https://www.kairolang.org/docs/language/functions-parameter-modes/#parameter-passing-modes).

A MOVE value always moves when it is passed by value; there is no annotation to write. A method that returns `self` [moves its receiver](https://www.kairolang.org/docs/language/moves/) too. Moves has the transfers that move only at a [last use](https://www.kairolang.org/docs/language/moves/#last-use-moves), the arms of an [`if` expression](https://www.kairolang.org/docs/language/moves/#if-expression-arms), and [loop and `case` binders](https://www.kairolang.org/docs/language/moves/#match-and-loop-binders).

### Pass-by-pointer optimization

A by-value parameter of a copyable class or struct that the function never changes is passed by reference when the function is private to its file, so the call makes no copy. An exported function keeps the by-value form; there, writing `const` on the parameter is how it is passed by reference. A type that is only a run of plain bytes, and a type that can only move, are passed as written. [How `x: T` is passed](https://www.kairolang.org/docs/language/functions-parameter-modes/#how-x-t-is-passed) has the conditions.

---

## Pointer Aliasing

Kairo allows multiple pointers to the same value. There is no exclusivity rule (at most one mutable pointer, or any number of const pointers) **in single-threaded code** unless the declaration is [`@strict`](https://www.kairolang.org/docs/language/tether-threading/#exclusivity-under-strict). Multiple `*T` to the same location is legal, and writing through one pointer is visible through all others:

```kairo
var x = 42
var p: *i32 = &x
var q: *i32 = &x
*p = 100
std::io::println(f"{*q}")   // 100 defined behavior
```

> [!IMPORTANT]
> This freedom is single-threaded only. The moment an allocation is shared across a thread boundary (captured into a [`spawn`](https://www.kairolang.org/docs/language/concurrency/#spawn)ed task), Tether switches to a stricter rule: one writer, or many readers, never both. Arbitrary mutable aliasing is permitted within one thread because a single-threaded race is impossible; across threads it is undefined behavior that no runtime check can rule out, so the rule tightens exactly at the boundary. See [Tether Threading](https://www.kairolang.org/docs/language/tether-threading/#threading).

This applies uniformly regardless of `const`:

```kairo
var x = 42
var p: *i32 = &x
var q: *const i32 = &x
*p = 100
std::io::println(f"{*q}")   // 100 *const prevents mutation through q, not through p
```

`const` is a **semantic check on the binding**, not an aliasing constraint. Of the [two questions a pointer declaration answers](https://www.kairolang.org/docs/language/variables/#the-const-binding-rule), "can I change the pointee?" is asked about one pointer only. `*const T` prevents the holder from mutating through that pointer. It does not prevent other pointers from mutating the same value. Tether does not change behavior based on `const` qualifiers it tracks provenance and lifetime independently of mutability.

### What Tether enforces

Tether does not restrict aliasing patterns in single-threaded code. What it does enforce:

**Provenance validity.** A pointer must refer to memory that is still live. Using a pointer after its target has been destroyed is a hard error. This is clause C1 of the [dereference obligation](https://www.kairolang.org/docs/language/tether-proof-model/#the-dereference-obligation), discharged by epoch tracking Tether proves the allocation has not been freed or relocated since the pointer was derived:

```kairo
var p: *i32
{
    var x = 42
    p = &x
}
*p = 10    // hard error: x is destroyed (epoch incremented), p is dangling
```

When provenance is intact but the epoch cannot be proven equal statically, this access falls back to a runtime epoch check rather than a hard error see [Tether Provenance and Epochs](https://www.kairolang.org/docs/language/tether-bounds/#provenance-and-epochs). It is a hard error only when provenance is lost entirely.

**Iterator invalidation.** A pointer into a container's buffer is invalidated by operations that may reallocate the buffer:

```kairo
var v: [i32] = [1, 2, 3]
var p: *i32 = &v[0]
v.push(4)           // may reallocate v's internal buffer
std::io::println(f"{*p}")    // hard error: p's provenance is invalidated by push
```

Tether detects this through [`.amt` summaries](https://www.kairolang.org/docs/language/tether-internals/#amt-summaries): `push`'s summary records that it may reallocate the backing buffer, so any live pointer into that buffer is flagged at the call site. **Invalidation is a hard error even when Tether can trace the reallocation** it is not a runtime-check fallback. The realloc is provable statically, re-validating every live pointer across every potentially-reallocating call would be expensive, and a use-after-realloc is almost always a real bug, so Tether errors rather than checks. Where the buffer is mutated through a path Tether cannot trace (an opaque container, a raw FFI call), Tether also errors rather than allowing an unprovable access. See [Tether Analysis scope](https://www.kairolang.org/docs/language/tether-proof-model/#the-dereference-obligation).

**Stack escape.** A pointer to a stack-allocated value cannot outlive the value. What happens when it tries depends on whether the value is **heap-promotable**:

```kairo
fn make() -> *i32 {
    var x = 42
    return &x
    // error: &x escapes make(); fix: var x = @create i32(); *x = 42, returned as the promoted owner type
}
```

A stack escape of a heap-promotable value is **an error with a mechanical fix (Tier P)**: the fix lifts `x` to the heap, which turns the escape into a legal ownership transfer. A stack escape with *no value to lift* (a borrow with no owner, an escape into an opaque sink where Tether cannot establish the heap-allocation pattern) is a hard error, with or without `-ftether-writes` there is nothing to transform. This is the split the [Tether Stack Pointers](https://www.kairolang.org/docs/language/tether-promotion/#stack-pointers) section details in full. Either way, the fix is to allocate explicitly or restructure.

> [!NOTE]
> **Data-race detection across threads** is enforced by Tether's strict threading mode. When an allocation is shared across a `spawn` boundary, Tether requires a single writer (or read-only sharing) and treats a second writer, or any unsynchronized write+read, as a hard error. The synchronization primitives that discharge these obligations depend on Kairo's concurrency runtime, which is not yet finalized the analysis shape is fixed, the runtime seam is not. See [Tether Threading](https://www.kairolang.org/docs/language/tether-threading/#threading) and [Concurrency](https://www.kairolang.org/docs/language/concurrency/).

### What Tether does not enforce

Tether does not prevent multiple mutable pointers to the same value in single-threaded code. This is intentional many valid patterns require mutable aliasing (parent/child pointers, graph structures, cache-and-source patterns). The tradeoff: Kairo allows more programs at the cost of not statically preventing all aliasing bugs; `@strict` opts a variable or type into the exclusivity check. Tether catches the ones that are provably wrong (dangling, invalidation, and across a thread boundary races) and lets the rest through.

### noalias optimization

When Tether proves that two pointers do not alias (point to different allocations or non-overlapping regions), it attaches `noalias` metadata to the LLVM IR. This enables the backend optimizer to perform more aggressive transformations (load/store reordering, vectorization) without the programmer writing anything. This is invisible the source code does not change, and the behavior is identical with or without the tag.

---

## Smart Pointer Promotion and Aliasing

`std::Unique`, `std::Shared` and `std::Weak` are not in the standard library in 0.3.4 (naming one is R021E), and Tether is implemented after the compiler stabilizes, targeted for 0.5.0. The examples below show the specified design.

When a heap pointer needs ownership semantics, the aliasing pattern determines which [smart pointer](https://www.kairolang.org/docs/language/pointers/#smart-pointer-promotion) type Tether names in the fix. Tether does not change the type unless `-ftether-writes` is set. See [Tether Ownership and Promotion](https://www.kairolang.org/docs/language/tether-promotion/#ownership-and-promotion).

```kairo
// Single owner, no aliasing -> Unique
var *cfg = @create Config(8080)
return cfg
// Tether: cfg has one owner -> Unique
```

```kairo
// Aliased, both pointers escape -> Shared
var *cfg = @create Config(8080)
server_a.config = cfg
server_b.config = cfg
// Tether: cfg is aliased across two live bindings -> Shared
```

```kairo
// Aliased, but the alias dies before escape -> Unique
var *cfg = @create Config(8080)
{
    var tmp: *Config = cfg
    validate(tmp)
}
// tmp is dead cfg has single ownership at this point
return cfg
// Tether: alias was short-lived, cfg is sole owner -> Unique
```

The promotion trigger is not "multiple pointers exist" but "multiple pointers exist AND the aliasing pattern requires shared ownership for safety." A short-lived alias that dies before the owner escapes does not force `Shared`.

Because Tether is whole-program, the cases where promotion is actually needed are narrow. Most pointers have fully contained lifetimes and require no promotion at all.

See [Tether Promotion Decision](https://www.kairolang.org/docs/language/tether-promotion/#ownership-and-promotion) for the full decision tree.

---

## Closure Captures

[Closures](https://www.kairolang.org/docs/language/closures/#capture-modes) capture variables from their enclosing scope. The capture mode determines the ownership relationship between the closure and the captured variable. Kairo has no reference types, so a closure holds either its own value or a pointer.

### Default capture (by value)

With no capture list, a closure captures every referenced variable by value, using its type's transfer semantics: COPY types are copied, MOVE types are moved. Captures happen at closure creation time, not at invocation:

```kairo
class Buffer {
    var data: [i32]

    fn Buffer(self) = default

    @copy
    fn Buffer(self, const other: Self) { self.data = other.data.copy() }
}

class UniqueFile {
    var handle: i32

    fn UniqueFile(self) = default

    @move
    fn UniqueFile(self, other: Self) = default

    fn close(self) { self.handle = -1 }
}

var buf = Buffer()       // COPY type
var file = UniqueFile()  // MOVE type

var closure = fn () {
    buf.data.push(1)     // operates on the closure's copy
    file.close()         // operates on the moved-in file
}

buf.data.size()        // ok: buf was copied, original is still live
file.handle              // compile error: file was moved into the closure
```

See [Moves](https://www.kairolang.org/docs/language/moves/#closure-captures) for what the compiler checks about a captured move-only value.

### Capture by pointer (`|*|`)

`|*|` captures all referenced variables by pointer. The closure holds `*T` to each captured variable and reaches it through explicit dereference. Mutations through the pointer affect the original:

```kairo
var count = 0

var inc = fn ()|*| {
    *count += 1    // modifies the original count through a pointer
}

inc()
inc()
count   // 2
```

Tether tracks pointer captures the same way it tracks any other pointer. If the closure escapes and the captured variable is stack-allocated, the heap-promotable / non-promotable split applies exactly as it does for any stack escape (see [Stack escape](#what-tether-enforces) above): a promotable value is a hard error with the fix, and a non-promotable one is a hard error with no fix:

```kairo
fn make_closure() -> fn() -> i32 {
    var x = 42
    return fn ()|*x| -> i32 { return *x }
    // error: x escapes through the closure; fix: capture by value or heap-allocate explicitly
}
```

Capture by value sidesteps the escape entirely: the closure owns its own copy with no lifetime dependency on the enclosing frame:

```kairo
fn make_closure() -> fn() -> i32 {
    var x = 42
    return fn () -> i32 { return x }
    // ok: x is copied into the closure, no lifetime dependency
}
```

> [!NOTE]
> When a closure is captured into a spawned task, pointer captures fall under Tether's threading rules: a `const *` (read-only) capture shares the allocation read-only across the boundary; a mutating `*` capture makes the allocation a shared *mutable* allocation and triggers the single-writer analysis. See [Tether Threading](https://www.kairolang.org/docs/language/tether-threading/#threading).

### Per-variable capture

Name variables in the capture list to choose a mode for each. Unqualified names are captured by value, `*`-prefixed names by pointer, and `const *`-prefixed names by const pointer:

```kairo
var a = Buffer()    // COPY
var b = 0

var closure = fn ()|a, *b| {
    a.data.push(1)   // closure's own copy of a
    *b += 1          // modifies the original b through a pointer
}
```

See [Closures](https://www.kairolang.org/docs/language/closures/) for the full capture syntax.

---

## Destruction Order

Values are destroyed at the end of their enclosing scope in **reverse declaration order**. This applies to stack-allocated, heap-allocated, and smart-pointer-promoted values alike:

```kairo
fn example() {
    var a = Resource("first")
    var b = Resource("second")
    var c = Resource("third")
}
// destruction order: c, b, a
```

The parts of one value follow the same rule, the reverse of construction:

- The elements of an array, a vector and a tuple are destroyed last to first.
- An object runs the body of its destructor, then destroys its fields, the last declared first, then its bases in the same way, the last one first.
- A by-value parameter that the function owns is destroyed when the function returns, after the function's locals, the last parameter first. The caller goes on after that.

```kairo
import std::io

class Tag {
    var id: i32

    fn Tag(self, id: i32) { self.id = id }
    @move fn Tag(self, other: Self) = default

    fn op finally(self) { std::io::print(f"~{self.id} ") }
}

class Base { var a: Tag = Tag(1) }

class Item derives Base {
    var b: Tag = Tag(2)
    var c: Tag = Tag(3)

    fn Item(self) = default
    fn op finally(self) { std::io::print("Item ") }
}

fn run(a: Tag, b: Tag) {
    var local = Tag(9)
}

fn main() {
    { var t = (Tag(1), Tag(2), Tag(3)) }   // ~3 ~2 ~1
    { var i = Item() }                     // Item ~3 ~2 ~1
    { var x = Tag(1); var y = Tag(2); run(x, y) }   // ~9 ~2 ~1
}
```

For smart pointers promoted by Tether (not in 0.3.4; the types do not exist in the standard library yet):

- `std::Unique<T>`: the object destructor runs at the end of the owning binding's lexical scope, in reverse declaration order.
- `std::Shared<T>`: each binding decrements the reference count at its own scope boundary in reverse declaration order; the *object* destructor and deallocation run once, when the last `Shared` reference's scope ends. The decrement order is lexical and deterministic; the object destructor fires at the final owner, which is not necessarily the last-declared binding in any single scope. See [Tether Destruction Timing](https://www.kairolang.org/docs/language/tether/#destruction-timing).
- `std::Weak<*T>`: invalidated at scope exit. Does not affect the reference count.

There is no drop-at-last-use optimization for observable destructors. Destruction of a value whose destructor has side effects (file close, lock release, flush) is tied to lexical scope, so the effect is predictable from reading the source. A value whose destructor is trivial may be reclaimed at last use, since that is unobservable see [Tether Destruction Timing](https://www.kairolang.org/docs/language/tether/#destruction-timing) for the trivial / non-trivial split.

### Temporaries

A [temporary](https://www.kairolang.org/docs/language/value-categories/#temporary) lives to the end of the statement that made it. In a header it ends at another point:

- The temporaries of an `if` or `while` condition are destroyed before the body runs.
- A `match` on a temporary keeps it to the end of the `match`.
- A `for` header keeps its temporaries [until the loop ends](https://www.kairolang.org/docs/language/control-flow/#for-range-and-iterator).

With `Tag` from above:

```kairo
fn positive(const t: Tag) -> bool { return t.id > 0 }
fn make(id: i32) -> Tag { return Tag(id) }

fn headers() {
    if positive(Tag(1)) { std::io::print("body ") }       // ~1 body
    match make(7) { default { std::io::print("arm ") } }  // arm ~7
}
```

---

## Moved-From State

After a value is moved, the source is **moved-from**. Using it is a compile error until it is assigned a whole new value; there is no "valid but unspecified" state as in C++. A move by value of a Kairo MOVE class that has a destructor is destructive in the cases listed in [Moves](https://www.kairolang.org/docs/language/moves/#which-moves-are-destructive): the moved-from object is not destroyed again, and the destructor runs once, on the last owner. A C++ type keeps C++'s rule: its moved-from object is still destroyed. The move check is part of the compiler and runs in every build; it does not depend on Tether.

[Moves](https://www.kairolang.org/docs/language/moves/) has the full rules: what moves, what the compiler catches (use after move, conditional and partial moves, moves through pointers, moves a called function makes), what it does not catch, and how destructive moves work.

## Summary

| Type category | Assignment | Source after | Function param        |
|---------------|------------|--------------|-----------------------|
| COPY          | Copy       | Live         | Copy (caller keeps)   |
| MOVE          | Move       | Invalidated  | Move (caller loses)   |
| NON_TRANSFER  | Error      | N/A          | Error                 |
| Struct        | Per field  | Per field    | Per field             |

Escape and ownership violations are a *hard error with the fix* in every build mode; `-ftether-writes` applies the fix in the compiled program and warns instead. They are never runtime checks; that is reserved for access obligations like bounds. See [Tether The Residual Table](https://www.kairolang.org/docs/language/tether-proof-model/#the-residual-table).

```kairo
// COPY: both sides live after transfer
var a = Config()
var b = a              // copy
a.method()             // ok
b.method()             // ok

// MOVE: source invalidated after transfer
var x = UniqueFile()
var y = x              // move
// x.method()          // compile error
y.method()             // ok

// Pointer aliasing (single-threaded): allowed, Tether checks provenance
var val = 42
var *p = &val
var *q = &val
*p = 100
std::io::println(f"{*q}")       // 100

// Closure capture by value (default)
var m = UniqueFile()
var f = fn () { m.use() }
// m is moved into f

// Closure capture by pointer
var n = 0
var g = fn ()|*| { *n += 1 }
g()
// n is 1
```
## See also

- [Moves](https://www.kairolang.org/docs/language/moves/)
- [Tether](https://www.kairolang.org/docs/language/tether/)
- [Ownership and Promotion](https://www.kairolang.org/docs/language/tether-promotion/)
- [Threading](https://www.kairolang.org/docs/language/tether-threading/)
- [Pointers](https://www.kairolang.org/docs/language/pointers/)
- [Class Lifecycle](https://www.kairolang.org/docs/language/classes-lifecycle/#lifecycle-categories)
- [Parameter Passing Modes](https://www.kairolang.org/docs/language/functions-parameter-modes/)
- [Closures](https://www.kairolang.org/docs/language/closures/)
- [Structures](https://www.kairolang.org/docs/language/structures/#copy-move-and-destruction)
