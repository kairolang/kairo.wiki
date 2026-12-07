
# Diagnostics

This page lists compiler error messages verbatim so they can be searched. Placeholders are written in braces: `{n}` is a number, `{x}` a parameter name, `{f}` a function name, and `[T; M]` the type as written in your code.

Some syntax errors are repaired exactly: the compiler reads the code as its fix-it writes it. When every syntax error in a build is one of these, type checking still runs and reports its own errors in the same build. The build fails either way, and no output is written.

---

## List Literals

### `array literal has {n} element(s), but '[T; M]' needs {m}`

A [list literal](https://www.kairolang.org/docs/language/collections/#list-literals) initializes a fixed array of a different length. The literal is not silently turned into a slice.

```kairo
var x: [i32; 4] = [1, 2, 3]    // error: array literal has 3 element(s), but '[i32; 4]' needs 4
```

**Fix:** give the literal the right number of elements, or change the target to `[T;]` or `[T]`.

### `cannot infer the type of an empty list here; annotate the target as '[T;]' or '[T]'`

`[]` has no elements to take a type from and no target to take one from.

```kairo
var e = []                     // error
var f: [i32] = []              // ok
```

**Fix:** annotate the target.

---

## Slice Literal Lifetime

A list literal that becomes a slice `[T;]` is a view of a temporary array. These errors report the positions where the view would outlive that array. See [Primitives](https://www.kairolang.org/docs/language/collections/#how-long-a-slice-literals-storage-lives).

### `a list literal returned from a function is a view of a temporary array and would outlive it; use '[T]' to own the elements, or bind the literal to a 'var' first`

```kairo
fn make() -> [i32;] {
    return [1, 2]              // error
}
```

### `a list literal assigned to a slice is a view of a temporary array and would outlive it; use '[T]' to own the elements, or bind the literal to a 'var' first`

```kairo
var s: [i32;] = [1]
s = [1, 2]                     // error
```

### `a list literal used as a field default is a view of a temporary array and would outlive it; use '[T]' to own the elements, or bind the literal to a 'var' first`

```kairo
struct S {
    var xs: [i32;] = [1]       // error
}
```

### `a list literal stored in a field is a view of a temporary array and would outlive it; use '[T]' to own the elements, or bind the literal to a 'var' first`

```kairo
var t = S{ xs: [1, 2] }        // error
```

**Fix, for all four:** declare the target `[T]` so it owns its elements, or bind the literal to a `var` in a scope that outlives the slice and use that variable.

> [!NOTE]
> Passing a slice literal or a temporary vector to a function that stores the slice is SC001E when the function's own body stores it. A store through a function value, a virtual method, a closure, a precompiled library function, or an element pushed into a container the callee reaches is not followed.

---

## Arrays

A fixed array `[T; N]` is not a value type. See [Primitives](https://www.kairolang.org/docs/language/collections/#arrays-t-n).

### `an array is not copyable; initialize it from a list literal, or view the source through a slice or a pointer`

```kairo
var a = [1, 2, 3]
var b = a                      // error
```

### SC162E note: `'[Mv]' is not a COPY type, and its 'copy' is declared only where 'Mv impl Copyable'`

This note follows SC162E "`'[Mv]' does not conform to 'Copyable'`" when a generic type's `copy` is declared in a bounded extension, which gives it only to instances whose argument meets the bound:

```kairo
extend <T impl Copyable> Vector<T> {
    fn copy(const self) -> Self { ... }
}
var a: [Mv] = ...              // Mv has no copy
var b = a.copy()               // SC162E, with this note at the use and one at the bound
```

A second note at the bound says which argument does not conform. **Fix:** make the argument type conform, or do not copy the container.

### `an array is not assignable; assign its elements, or go through a slice`

```kairo
var a = [1, 2, 3]
var b = [4, 5, 6]
b = a                          // error
```

### `parameter '{x}' takes an array by value; write 'const', '@inout', or take a slice`

```kairo
fn f(xs: [i32; 3]) { }         // error
fn f(const xs: [i32; 3]) { }   // ok
fn f(@inout xs: [i32; 3]) { }  // ok
fn f(xs: [i32;]) { }           // ok
```

### `'{f}' returns an array; an array is not returned by value, return '[T]' or fill an '@inout' parameter`

```kairo
fn g() -> [i32; 3] { ... }     // error
fn g() -> [i32] { ... }        // ok
fn g(@inout out: [i32; 3]) { } // ok
```

### SC027E: no conversion from a slice to a vector of other elements

Message: `no conversion from '[i32;]' to '[i64]': a slice converts only to a vector of its own elements, '[i32]'`

A slice casts to the vector of its own elements, `s as [T]`, which allocates and copies each element as `s.to_vec()` does. A vector of other elements is no conversion, and there is no fix-it, since the copy keeps the elements as they are:

```kairo
fn f(s: [i32;]) -> usize {
    var v = s as [i32]               // ok: a new vector
    var w = s as [i64]               // error SC027E
    return v.size() + w.size()
}
```

A slice of move-only elements is SC153E instead: `'as [Token]' on '[Token;]' needs 'Token impl Copyable', which its 'op as' requires`, with a note at `Token`'s declaration. See [Casting](https://www.kairolang.org/docs/language/casting/#conversion-through-a-constructor).

---

---

## Macros and Methods

### R008E: a macro call has more arguments than the macro takes

Message: `macro 'one!' expects at most 1 arguments, got 2`

A call that passes more arguments than the macro declares is R008E; match the call to the macro's parameter list:

```kairo
macro one!(a) { a }
var x = one!(1, 2)               // error R008E
```

### SC062E: `len`, `length` and `count` on a vector

Message: `'len' is a field of '[i32;]', not a method; its length is 'size()'`

`len()`, `length()` and `count()` on a vector or slice are not methods. The fix-it replaces the name with `size()`:

```kairo
fn f(v: [i32]) -> usize {
    return v.len()               // error SC062E, fix-it: size
}
```

---

## Overload Resolution

### `call to '{f}' is ambiguous: more than one candidate matches at the same rank`

Two or more [overloads](https://www.kairolang.org/docs/language/functions-overloading/#overload-resolution) are viable and neither is an exact match, so there is nothing to choose between them. Conversions are not ranked against each other.

```kairo
fn f(xs: [i32;]) { }
fn f(xs: [i32]) { }

f([1, 2, 3])                   // error: call to 'f' is ambiguous
f([1, 2, 3] as [i32])          // ok
```

**Fix:** make the argument's type explicit with `as` or a typed local. See [Primitives](https://www.kairolang.org/docs/language/conversion-lattice/#list-literal-arguments).

---

## Where Clauses

### `no fallback overload for '{f}' when where condition fails`

Every [`where`](https://www.kairolang.org/docs/language/where/#fallback-requirement)-constrained overload needs a fallback: an overload of the same signature with no `where` clause, or conditions the compiler can prove cover every value. A note says what to add.

```kairo
fn root(x: f64) -> f64 where x >= 0.0 { return x }   // error: no fallback
fn root(x: f64) -> f64 { return 0.0 }                 // ok: the fallback
```

**Fix:** add an overload without a `where` clause.

### `'where' is not allowed on ...`

A `where` clause is runtime dispatch among overloads, so it is an error on a type (`'where' is not allowed on a class`, with a fix-it to `requires`), on an interface method, on an `unsafe` function (SC228E: unsafe functions take no part in `where` dispatch), and on a closure. A guarded overload also needs a body (`a guarded overload of '{f}' needs a body`).

### `every overload in the 'where' dispatch of '{f}' must have the same {what}`

The overloads of one dispatch become one function, so they must agree on return type, `const self`, `inline`, `-> !` and linkage. A note points at the first overload.

### `'where' guard of '{f}' is unreachable` / `overlaps an earlier one` / `never holds` (warnings)

The compiler compares conditions that test integer parameters against constants. A condition inside an earlier one never fires (a note points at the earlier one); a condition that partly overlaps an earlier one sends the shared values to the earlier overload; a contradictory one (`x > 5 && x < 3`) never holds. See [Declaration Order](https://www.kairolang.org/docs/language/where/#declaration-order-determines-priority).

---

## Default Arguments

### SC106E: a default argument refers to another parameter or `self`

A default is evaluated with no access to the call's other arguments, so it cannot name them.

```kairo
fn a(x: i32, y: i32 = x) { }          // error SC106E
fn m(self, y: i32 = self.v) { }       // error SC106E
```

**Fix:** add an overload that leaves the parameter out and forwards the value. See [Functions](https://www.kairolang.org/docs/language/functions-parameters/#a-default-stands-alone).

### SC107E: a named argument skips a defaulted parameter of an imported C++ function

C++ leaves out only trailing arguments and applies the defaults of the omitted ones. A call that names a later parameter while an earlier defaulted one is omitted passes that parameter its default's value when the default is a constant (an integer, an enumerator, a `bool`, a `float` or `double`, a null pointer). A default that is not a constant has no value to pass.

```kairo
// C++: int next_scale();  void blit(int x, int y = next_scale(), int scale = 1);
blit(4, scale: 2)            // error SC107E: y's default is a call
```

**Fix:** pass the earlier arguments explicitly: `blit(4, y: 0, scale: 2)`. See [Functions](https://www.kairolang.org/docs/language/functions-parameters/#defaults-on-imported-c-functions).

---

## Lifecycle

### SC057E: more than one transfer constructor

A class has exactly one transfer constructor. It is an error to declare both a `@copy` and a `@move` transfer constructor, unless both are `= delete` (the non-transferable form), and it is an error to declare two transfer constructors of the same kind, such as `@copy` with and without `const`.

```
'{X}' declares both a '@copy' and a '@move' transfer constructor; pick one (both may be '= delete' together, which makes the class non-transferable)
'{X}' declares more than one '@copy' transfer constructor; a class has exactly one transfer constructor
```

```kairo
class Bad {
    @copy fn Bad(self, const other: Self) = default
    @move fn Bad(self, other: Self) = default       // error SC057E
}

class TwoCopies {
    @copy fn TwoCopies(self, const other: Self) = default
    @copy fn TwoCopies(self, other: Self) = default // error SC057E
}
```

**Fix:** keep one transfer constructor. See [Classes](https://www.kairolang.org/docs/language/classes-lifecycle/#the-transfer-constructor).

### SC110E: a constructor has the shape of a transfer constructor but is not declared as one

A constructor that takes `Self` first and defaults every later parameter is a transfer constructor, and is written only as `@copy fn X(self, const other: Self)` or `@move fn X(self, other: Self)`.

```kairo
class A {
    fn A(self, other: Self) { }               // error SC110E: no marker
}
class B {
    fn B(self, @move other: Self) { }         // error SC110E: a mode on the parameter
}
class C {
    fn C(self, other: Self, k: i32 = 0) { }   // error SC110E: a defaulted extra parameter
}
```

**Fix:** put `@copy` or `@move` on the constructor and write the parameter bare. See [Classes](https://www.kairolang.org/docs/language/classes-lifecycle/#the-transfer-constructor).

### SC129E: a defaulted transfer constructor cannot be generated

A defaulted `@copy` constructor needs every base and field to be copyable; a defaulted `@move` needs every base and field to be movable or copyable. The error names the field or base that is not.

```
'{X}' cannot have a defaulted copy constructor: field '{f}' of type '{T}' is move-only
'{X}' cannot have a defaulted move constructor: field '{f}' of type '{T}' is not transferable
'{X}' cannot have a defaulted copy constructor: base '{B}' is not transferable
```

```kairo
class Unique {
    @move fn Unique(self, other: Self) = default
}

class CopiesUnique {
    var u: Unique
    @copy fn CopiesUnique(self, const other: Self) = default   // error SC129E: 'u' is move-only
}
```

**Fix:** write the transfer constructor body yourself, change its kind, or `= delete` it. See [Classes](https://www.kairolang.org/docs/language/classes-lifecycle/#defaulted-moves-of-non-movable-members).

### SC356E: `@relocatable` on a record that cannot be relocated

`@relocatable` says a value of the record may be moved by copying its bytes, so the record is passed and returned like a plain struct of the same layout. That holds only when it holds for every part of the record. The error is reported on a record that is polymorphic, whose transfer constructors are deleted, or that holds a base or field that is not relocatable; the note points at that base or field and says why. A field whose type is a generic parameter is checked for each instance. The list of relocatable types is in [Attributes](https://www.kairolang.org/docs/language/attributes/).

```kairo
class Name {
    var p: *u8?
    @move fn Name(self, other: Self) { }
    fn op finally(self) { }
}

@relocatable            // error SC356E: field 'name' of type 'Name'
class Entry {
    var name: Name
    var id: i32
}
```

**Fix:** mark the field's type `@relocatable` too, if moving its bytes is correct for it; hold it through a pointer; or remove `@relocatable` from the record.

---

### SC361E: an `extend` block on a union

A union cannot be extended.

```kairo
union Bits { var i: i32; var f: f32 }
extend Bits { fn zero(self) { } }   // error SC361E
```

**Fix:** write a free function, or wrap the union in a struct and extend that. See [Extends](https://www.kairolang.org/docs/language/extends/#what-can-be-extended).

### SC377W: a `@move` constructor never writes its source

Message: `the '@move' constructor of '{X}' never writes 'other', so both objects keep the resource and the destructor runs on each`

A `@move` constructor with a body that only reads `other`, in a class with a destructor, leaves source and target holding the same address, and the destructor then runs on both. The warning appears only when the class holds a pointer: a pointer field, directly or inside a by-value part that has no destructor of its own (a fixed array, a nullable, a tuple, a trivially destroyed struct), or a base class that holds one. A field whose type has a destructor (a `string`, a vector) releases what it holds itself, and a field whose type is a generic parameter is not counted. A class of plain numbers is not reported.

```kairo
class Owns {
    var p: unsafe *i32

    fn Owns(self) { self.p = &null }
    @move fn Owns(self, other: Self) { self.p = other.p }   // warning SC377W
    fn op finally(self) { /* releases self.p */ }
}
```

**Fix:** in the constructor, reset every pointer the source holds, including one inside an array or tuple field (`other.p = &null`).

---

---

## Enums

The same code is an error for a defaulted `@move` constructor (`= default`) in a class whose destructor has a body and that holds a pointer: `'Owner' cannot have a defaulted '@move' constructor: it would leave the address in 'node' in the moved-from value, and the destructor runs on both`. Write the `@move` constructor and reset the source's fields.

### SC128E: an enum discriminant does not evaluate or does not fit

A discriminant must be an integer constant expression whose value fits the enum's underlying type. The message says which part failed.

```
an enum discriminant must be an integer constant that fits '{T}'; this one does not evaluate: {reason}
an enum discriminant must be an integer constant that fits '{T}'; it is {n}, which does not fit
```

```kairo
enum Small derives u8 {
    Top = 255,
    Past,              // error SC128E: 'Past' is one past 'Top', so it is 256
}

enum Order {
    A = Late,          // error SC128E: 'Late' is declared below this variant
    Late = 1,
}
```

**Fix:** use only literals, operators, `as` to an integer type, and earlier variants, and keep the value in range or widen the underlying type. See [Enums](https://www.kairolang.org/docs/language/enums-plain/#discriminant-values).

### SC130E: two variants of an enum have the same value

```
'{V}' has the same value as '{W}' ({n})
```

```kairo
enum Flags {
    A = 1,
    B = 1,             // error SC130E
}
```

Imported C++ enums are exempt.

**Fix:** give each variant a distinct value. See [Enums](https://www.kairolang.org/docs/language/enums-plain/#discriminant-values).

### SC252E: a constant cast into a closed enum is no variant's value

`as` into a [closed](https://www.kairolang.org/docs/language/enums-plain/#closed-and-open-enums) plain enum with a constant that no variant has.

```
{n} is not a value of '{E}': a closed enum holds only its variants' values
```

```kairo
enum Color derives u8 { Red, Green, Blue }

var c = 3 as Color     // error SC252E: 3 is not a value of 'Color'
```

The note points at the enum. When the enum is declared in the same file, a fix-it inserts `@open` before its `enum` keyword.

**Fix:** cast a value one of the variants has, or declare the enum `@open` if it is meant to hold other values. A non-constant operand is not an error: it is checked when it runs and crashes on a miss.

### SC143E: `@open` on something other than a plain enum

```
'@open' does not apply to an ADT enum: no cast makes its tag, so it is always closed
'@open' does not apply to this declaration; only a plain enum can be open
```

The fix-it removes the attribute.

### SC145E: an unknown or misplaced attribute

```
unknown attribute '@fast_call'
'@packed' applies only to a class, struct or union
'@align' expects one integer literal that is a power of two, at most 268435456: '@align(16)'
'@no_warn' 'SC145E' is an error; only a warning can be suppressed
```

The unknown name is SC145E, a built-in attribute where it does not apply is SC143E, and a bad argument is SC144E.

No [attribute](https://www.kairolang.org/docs/language/attributes/#unknown-and-misplaced-attributes) is accepted and ignored: a name the compiler does not know, a built-in attribute where it does not apply, and a bad argument are errors. A note suggests a close built-in name; the fix-it removes the attribute.

### SC205E: a pack-expanded variant is malformed

A [pack-expanded variant](https://www.kairolang.org/docs/language/enums-adt/#variadic-enums) `V { e: E }...` must have a payload that names the enum's type pack, must be the enum's last variant, and must be its only one. A pack named in a variant without `...` is the same error.

```
variant '{V}' is followed by ... but has no payload, so there is nothing to expand
variant '{V}' is followed by ..., but its payload names no type pack of '{E}'
pack-expanded variant '{V}' must be the last variant of '{E}'
'{E}' already has a pack-expanded variant, '{V}'; an enum expands its pack once
variant '{V}' names the type pack '{P}', but is one variant; add ... after it to make one variant per element of '{P}'
```

```kairo
enum <T, ...E> R {
    Err { e: E },        // error SC205E: add ... after it
    Ok { v: T },
}
```

A fix-it removes a `...` that expands nothing, or adds the missing one.

**Fix:** follow the variant that holds the pack with `...` and put it last.

### SC256E: no expansion of a pack-expanded variant fits

A construction or a pattern names a pack-expanded variant, and its payload type picks no expansion, or several. A pattern must write the type on the binder of the pack field when there is more than one expansion; a fix-it writes the first one's. The note lists the expansions.

```
no '{V}' of '{T}' holds a '{U}'
a '{U}' fits more than one '{V}' of '{T}'; the payload's type must pick one
'{V}' is one variant per element of a pack in '{T}'; name the payload's type to pick one
'{T}' has no '{V}' variant: its pack is empty
```

The last message, for a pack with no elements, is SC255E.

```kairo
enum <T, ...E> Outcome { Ok { value: T }, Err { error: E }... }

var o: Outcome<i32, i64, f64> = .Err { error: 1 }   // error SC256E: an i32 fits both
match o {
    case .Err(var error) { }                         // error SC256E: name the type, 'var error: i64'
    default { }
}
```

**Fix:** give the payload a value of exactly one element's type, and write `var error: T` in the pattern.

### SC203E: a type pack or a pack parameter where one value or type is expected

A type pack (`...T`) stands for several types and a pack parameter (`...xs: T`) for several values, so neither can be used as one. A pack is written expanded as an argument (`Box<T...>`, `f(xs...)`), as the type of a `...` parameter, or, for a pack parameter, iterated with `for`.

```
'{T}' is a type pack and stands for several types; a field cannot have it as its type
'{xs}' is a pack of values with different types; pass it on expanded as an argument, or iterate it with a for loop
a pack expansion is written only as a call argument, where it passes each element as its own argument
only a pack parameter can be expanded
```

The first message is SC203E, the second SC207E, and the last two SC206E.

```kairo
class <...T> Holder { var xs: T }     // error SC203E
fn <...T> f(...xs: T) {
    var y = xs                         // error SC207E
    for x in xs { }                    // fine
    g(xs...)                           // fine
}
```

**Fix:** expand the pack, or iterate it.

### SC123E: a variant name does not fit the expected type

A `.V`, or a pattern head, must name a variant of the enum it is checked against. It covers construction as well as [`match` patterns](https://www.kairolang.org/docs/language/pattern-matching/#enum-variant-matching): `.V` with no expected enum type, `.V` against a type that is not an enum, a variant the enum does not have, a variant of another enum, a type that is not the matched type, and a name that is not a variant, a constant or a type.

```
'.{V}' names an enum variant, but nothing here gives it an enum type; write the enum's name before it
'.{V}' names an enum variant, but the expected type is '{T}', not an enum
'.{V}' names an enum variant, but the matched value is '{T}', not an enum
'{E}' has no variant named '{V}'
'{E}::{V}' is a variant of another enum; the matched value is '{T}'
this pattern matches '{T}', but the matched value is '{U}'
'{E}' is an enum; name one of its variants
'{x}' is not a variant, a constant or a type, so it cannot be matched against; to bind the value to a new name, write 'var {x}'
```

```kairo
enum Dir { North, South }

fn main() -> i32 {
    var a = .North           // error SC123E: nothing gives '.North' an enum type
    var b: i32 = .North      // error SC123E: 'i32' is not an enum
    var c: Dir = .East       // error SC123E: 'Dir' has no variant named 'East'
    match 3 {
        case .North { }      // error SC123E: the matched value is 'i32', not an enum
        default { }
    }
    return 0
}
```

**Fix:** give `.V` an expected enum type, or write the enum's name before it (`Dir::North`). See [Enums](https://www.kairolang.org/docs/language/enums/#shorthand-syntax).

### SC131E: a variant is built with the wrong shape

A variant is built from its own payload: every field once, by name, in braces exactly when it has a payload. A field name the payload does not have is SC040E, as for a struct.

```
'{E}::{V}' carries a payload; give its fields in braces after the name
'{E}::{V}' carries no payload; write it without braces
'{E}::{V}' is missing field '{f}'
field '{f}' of '{E}::{V}' is given twice
```

```kairo
enum Shape { Circle { r: i32 }, Rect { w: i32, h: i32 }, Empty }

fn main() -> i32 {
    var a = Shape::Rect { w: 1 }               // error SC131E: missing field 'h'
    var b = Shape::Rect { w: 1, w: 2, h: 3 }   // error SC131E: 'w' given twice
    var c = Shape::Empty { }                   // error SC131E: no payload, no braces
    var d = Shape::Circle                      // error SC131E: a payload needs braces
    return 0
}
```

**Fix:**

```kairo
enum Shape { Circle { r: i32 }, Rect { w: i32, h: i32 }, Empty }

fn main() -> i32 {
    var a = Shape::Rect { h: 2, w: 1 }
    var c = Shape::Empty
    var d: Shape = .Circle { r: 3 }
    return 0
}
```

See [Enums](https://www.kairolang.org/docs/language/enums-adt/#construction).

### SC173E: a constructor does not initialize a field that has no default

A field with no initializer whose type has no default (`bool`, an enum with payloads, a class with no default constructor, an array of any of these) is initialized by every constructor, like a `const` member: the constructor's first whole write of it is its initialization, and an array field may instead be built element by element, each element written once with a constant index. See [Classes](https://www.kairolang.org/docs/language/classes/#fields-without-a-default).

```
constructor of '{C}' does not initialize field '{f}', and {why}
field '{f}' is not initialized on every path through the constructor of '{C}', and {why}
'{f}' is written in part before it is initialized, and {why}
a defaulted constructor of '{C}' cannot initialize field '{f}', and {why}
array field '{f}' is initialized on some paths through the constructor of '{C}' only; an array is not assignable, so its one initialization must be on every path
'self' is used before the constructor has initialized its fields
array field '{f}' is built element by element, but element 1 is (elements 1 and 3 are) not initialized on every path through the constructor of '{C}', and {why}
element {k} of '{f}' may already be initialized here; each element is initialized exactly once before '{f}' is whole
the index of an element write that builds '{f}' must be a constant
index {k} is out of range for '{f}', which has {N} elements
an element of '{f}' is initialized inside a loop; each element of an array field built element by element is written exactly once, with a constant index
'{f}' is read before all of its elements are initialized: elements 1 and 2 are not initialized yet on every path
```

`{why}` says why the type has no default, the same reason a local gets (`'Frame' is an enum with payloads, so no variant is its default`). The note points at the field. Element by element, the messages name the elements still missing, the earlier write of a duplicate, or where the array started being built; a write into an element (`self.toks[0].n = 1`) or into an array of arrays does not build anything, and a note says so.

```kairo
enum Frame { Burst { base: i32, count: i32 }, Idle }

class Batch {
    var frames: [Frame; 3]

    fn Batch(self, c: bool) {    // error SC173E: elements 1 and 2 are not initialized on every path
        self.frames[0] = .Idle
        if c { self.frames[1] = .Idle }
    }
}
```

**Fix:** build the field on every path before any method call, whole (`self.frames = [.Idle, .Idle, .Idle]`) or one write per element; or give it an initializer at its declaration.

An array field's one whole write in a constructor is its initialization, so a second one, one inside a loop, or one after an element was already built, is SC071E (`an array is not assignable; 'frames' may already be initialized here`).

---

## Panic

These are the [panic](https://www.kairolang.org/docs/language/panic/) effect checks: every error a call or a `panic` may produce is handled with `try`/`catch` or propagated by a `panic` function. Messages name every type involved; a set is listed in a fixed order.

### SC179E: a variable used before it is initialized

`'ok' is used before it is initialized on every path` / `'n' is declared without an initializer, and 'bool' has no zero state: a default would have to guess true or false; Kairo has no uninitialized variables`. A variable declared without an initializer starts from its type's default. A local whose type has none (`bool`, an enum with payloads, a record with no default constructor, an array of these) may be assigned later, and holds no object until a whole assignment builds it. Reading it, passing it, capturing it or writing part of it on a path that has not assigned it is this error at that use, with a note at the declaration. A local that nothing assigns is allowed; only a use of it is this error. At the declaration it is this error for a static, a global, a `const`, the variable of a C-style `for`, a local of a constructor, of an `eval`, `async` or `finally` body or of a script's top-level statements, a local assigned inside a `finally` body, and a fixed-size array that a later statement assigns.

**Fix:** give the variable an initializer, or assign it on every path before it is used. See [Default Initialization](https://www.kairolang.org/docs/language/variables/#default-initialization).

### SC221E: `unhandled panic: '{f}' may panic with '{E}', and '{g}' is not marked 'panic'`

A call to a panicking function, or a `panic` statement, in a function with no `panic` specifier, where no enclosing `try` catches the types listed. Two fix-its: mark the function `panic` to propagate, or wrap the call in `try ... catch => crash!()` to handle it there. The same check applies to a closure (`... and the closure is not marked 'panic'`).

```kairo
fn parse_port(s: string) panic -> i32 { ... }

fn bad() -> i32 {
    return parse_port("8080")   // error SC221E
}
```

**Fix:** mark `bad` `panic`, or handle the error: `return try parse_port("8080") catch => 8080`.

### SC221E: `'{E}' is not in the declared panic set of '{f}'`

A function (or closure) with a [declared set](https://www.kairolang.org/docs/language/panic/#declared-panic-sets) `panic(E1, E2)` panics with, or propagates, a type outside it. The note points at the callee the type comes from; the fix-it adds the type to the list.

```kairo
fn load(path: string) panic(IOError) -> i32 {
    return parse_port(read_file(path))   // error: 'RangeError' is not in the declared panic set of 'load'
}
```

### SC213E: `'main' cannot panic` / `a panic cannot reach 'main'`

`main` can never be `panic` (SC213E, fix-it: remove it), and an error that would reach `main` unhandled is SC221E, reported at the call that propagates it, with a fix-it handling it there or stopping the program with [`crash!()`](https://www.kairolang.org/docs/language/panic/#main-and-crash). A script's top-level code follows the same rule (`a panic cannot reach a script's top level`).

### SC214E: `'{f}' cannot be both 'panic' and '-> !'`

A `panic` function returns its error to the caller; a `-> !` function never returns. Fix-it: remove `panic`.

### SC215E: `{what} cannot panic: it runs where no call is written, so nothing could handle the error`

An `@implicit` conversion and `op panic` are called by the language where no call is written, so an error from them could never be caught. Fix-it: remove `panic`.

### SC215E: `a constructor cannot panic` / `a destructor cannot panic`

No constructor (one with parameters, the default constructor, a transfer constructor) and no destructor (`op finally`) can [panic](https://www.kairolang.org/docs/language/classes-lifecycle/#constructors-and-destructors-never-panic): an object is built whole or not at all, and a destructor runs on every exit, where nothing could take an error. Marking one `panic` is `a constructor cannot panic: an object is either built whole or not at all` (or the destructor's reason), with a fix-it removing `panic`. A panic that would escape one's body is SC221E, `a constructor cannot panic: '{f}' may panic with '{E}', which is not handled`, with fix-its handling it there or stopping the program with `crash!()`. For a constructor, a note says that construction which can fail belongs in a static factory function.

```kairo
class Conn {
    var fd: i32
    fn Conn(self, n: i32) { self.fd = open_fd(n) }   // error: a constructor cannot panic
    static fn open(n: i32) panic -> Conn { return Conn(open_fd(n)) }   // fine
}
```

### SC212E: `type '{T}' cannot be panicked: {why}`

An error is returned and propagated by value, so a type a `panic` raises, a declared set names, or a `catch` names (`cannot be caught`) must be movable, complete, and a value: not a reference, not `void`. The reason says which rule failed, and a note points at the type.

```kairo
class Pinned {
    fn Pinned(self) {}
    @move fn Pinned(self, other: Pinned) = delete
}
fn f() panic -> i32 { panic Pinned() }   // error: it is not movable
```

### SC222E: `a global's initializer cannot panic` / `cannot hold a 'try'`

A global's (or static field's) initializer runs at file scope: there is no function for an error to propagate to, and no place for a `try`. Initialize it in a function instead. A field's default and a parameter's default may call a panicking function only inside a `try` that handles everything (`a field's default cannot panic: ...`, SC221E).

### SC218E: `the panic set of ... must be declared`

A bare `panic` where the set is a contract or has no body to infer from: a [function type](https://www.kairolang.org/docs/language/panic/#where-a-declared-set-is-required) (`the panic set of a 'fn' type must be declared`), an interface requirement, a `virtual` method of a base class, or a closure (`a closure's panic set must be declared`). Where there is a body, the fix-it writes the set it was inferred to be (or removes `panic` when nothing panics); otherwise a note says there is no body to infer from.

```kairo
var retry = fn () panic -> string { return read_file("x") }   // error: write 'panic(IOError)'
```

### SC208E: `'{E}' is not in the panic set of '{Base::m}', which this overrides` / `implements`

An [override](https://www.kairolang.org/docs/language/panic/#subsets)'s set must be a subset of the base method's, and a conforming method's a subset of the interface requirement's. The fix-it adds the type to the base's or the requirement's declared set. Overriding a method that does not panic with one that does is `an override cannot panic when '{Base::m}', which it overrides, does not`. A generic base's or interface's set is read at the arguments the class derives it at or conforms to (`class D derives Base<B>` holds `run` to `Base<T>::run`'s `panic(T, A)` as `panic(B, A)`), and then no fix-it is offered: the base's own list names its parameters.

### SC219E: `'{f}' is used as a value, but its panic set is inferred`

A function value's type carries its panic set (`fn() panic(IOError) -> i32`), and a set inferred from the body is not known when the value's type is given. Declare it; the fix-it writes the inferred set. Converting between function types follows the [subset rule](https://www.kairolang.org/docs/language/panic/#subsets): a function whose set is not a subset of the target's is a type mismatch (`cannot convert 'fn () panic(E, F) -> i32' to 'fn () panic(E) -> i32'`).

### SC217W: `the panic set of public function '{f}' is inferred ({E}); declare it ...`

Only when building a library (`--shared`): a `pub` function's inferred set is API surface that changes when the body does. The fix-it writes the set.

### SC210W: `this arm never runs: '{T}' is not in the panic set of its 'try' (...)`

A `catch e: T` whose `T` the `try` body cannot panic with. A warning, not an error, so that a library removing an error from a function's set does not break callers that still catch it. The fix-it removes the arm. Arms match [exact types](https://www.kairolang.org/docs/language/panic/#arms-match-exact-types): `catch e: Base` does not catch a `Derived`. A C++ type outside the set is a [C++ exception](https://www.kairolang.org/docs/language/c-cpp-exceptions/#exceptions) arm and is never reported.

### SC211W: `'finally' runs when the enclosing block exits, like any 'finally', not when the 'try' before it finishes`

A `finally` written directly after a `try`/`catch`, on the line of its closing brace (`} finally {`) or the next, is the ordinary [scope-exit `finally`](https://www.kairolang.org/docs/language/panic/#finally): it runs when the enclosing block is left, after whatever follows it in the block, and a `return`, `break` or uncaught panic leaving the `try` never reaches it, so it does not run on that path. A note points at the closing brace where it runs, another at the `try`. There is no fix-it, since no edit keeps the meaning and silences it. To clean up as soon as the `try` is done and on every way out of it, register the `finally` first, in a block of its own: `{ finally { ... } try { ... } catch { ... } }`.

### SC253W: `'{p as *D}' crashes the program when the object is not a '{D}'; use '{p as *D}?' and test the result for cleaner handling`

Every [asserting downcast](https://www.kairolang.org/docs/language/casting/#downcasting-base-to-derived) warns: on the wrong dynamic type it crashes the program (it is not a panic and cannot be caught). The fix-it appends `?`, turning it into the checked downcast, which yields null on a miss.

### SC209E: `a second 'catch' arm for '{T}': the first one already catches it`

Two arms of one `try` name the same type. The error is on the second arm, a note points at the first, and a fix-it removes the second.

### SC240E: `no 'catch' arm may follow a bare 'catch': it already handles everything`

Any arm after a bare `catch`, which has already handled everything, is an error with a fix-it removing the arm; the note points at the bare `catch`. In the expression form an arm after the default is a syntax error (S054E).

### SC209E: `two 'catch' arms of one 'try' catch '{T}' in '{f<A>}': the first takes every '{T}', and the second never runs`

In a [generic function](https://www.kairolang.org/docs/language/panic/#generic-functions), two arms that name different types in the body (`catch e: T` beside `catch e: Missing`) catch the same type at some instantiation (`T = Missing`). Reported where that instantiation is used, with notes at both arms and, when a generic body reached the instantiation, one note per call in the chain. Catch the parameter's type in its own function, or bound the parameter so the two cannot meet.

### SC216E: `the panic set of '{f}' grows without bound: it calls itself (or a function that calls it) at ever-larger type arguments`

A [generic function](https://www.kairolang.org/docs/language/panic/#generic-functions) whose inferred set includes what a recursive call at a larger type raises (`f(Box<T> { v: x })` inside `f<T>` lets `Box<T>` through, which lets `Box<Box<T>>` through, and so on). Declare the set, and catch what the recursive call adds outside it.

### SC220E: `'catch' of the C++ exception '{T}' in a build without C++ exceptions (-fno-exceptions, or a target with no OS)`

A `catch e: T` arm whose `T` is a C++ type outside the `try` body's panic set [catches a C++ exception](https://www.kairolang.org/docs/language/c-cpp-exceptions/#c-to-kairo), which needs C++ exceptions. They are off with `-fno-exceptions`, and by default for a target with no OS (or `--freestanding`). A note points at the C++ type; the fix-it removes the arm.

**Fix:** remove the arm, or build with `-fexceptions`.

### SC201E: `'op panic' takes 'const self'` / `'op panic' must return 'string'`

[`op panic`](https://www.kairolang.org/docs/language/operator-overloading/#op-panic) is optional, but when a type defines it, it is `fn op panic (const self) -> string`. Fix-its insert `const` and write `string`. An operand besides `self` is SC055E (`'op panic' takes no operand besides the receiver`).

### S055E: `an explicit panic set names at least one error type`

`panic()` with nothing inside, in a function header, a closure or a function type. A bare `panic` already means an inferred set. Fix-it: remove the parentheses.

### SC223E: `'{A}' and '{B}' cannot be in one panic set: both have type id 0x{id}`

Every error type has a 32-bit type id, the tag its errors are stored with, computed from the type's full name so every file agrees on it. Two types whose ids are equal cannot be in one panic set: their errors would be indistinguishable. This is astronomically rare; it is reported where the set is formed, with a note at each type.

One case is not rare: two builtins that are the same C++ type on the target. `usize` is C++'s `size_t`, which is `u64` on most 64-bit targets (and `u32` on 32-bit ones); `isize` likewise is `i64` or `i32`. On such a target the pair has one type id, and the message says so instead: `'usize' and 'u64' cannot be in one panic set: on this target both are the C++ type 'unsigned long', so their tags are one`. Where `size_t` is a type of its own (Darwin), the two can share a set.

**Fix:** rename one of the two types, or keep them in different sets (handle one of them before the other propagates). For a builtin pair, panic with one of the two, or wrap one in a struct.

### OPT002R: `'{Panic}' is {n} bytes, so a function returning it returns through memory, not in two registers`

A remark, not a warning. A panicking function's result is returned in two registers while it is at most 16 bytes: the tag and site word, plus a payload of at most 8 bytes. One wider error type (or a wider return type) makes every function with that set return through memory: correct, just slower. The remark names the widest payload.

**Fix:** nothing is required. To keep the fast path, panic with a small error (an id, or a pointer to the details).

### OPT003W: `'{S}' is {n} bytes; ordered by alignment it would be {m}`

A struct, class or enum variant payload is laid out field by field, each at its alignment, so a narrow field before a wider one leaves a gap. The compiler stores the fields of most records in the order that leaves the least padding, whatever order they are declared in. The warning fires for a record that keeps an order the compiler may not change (it or a field carries `@align`, a field has a constructor or a destructor, a field's size is not known where the order is decided, or it is `@layout(declared)`) and that is larger than the same fields ordered by alignment and then size, widest first. With `-Wfield-order` it also fires for a record the compiler stores in a better order than declared, and then gives the size in declaration order and the size as stored. A note (OPT003N) at the first field lists that order; fields that tie keep their declared order. For an enum payload that starts after the tag, the narrowest-first order is suggested when it is smaller, since it fills the gap behind the tag.

```kairo
@layout(declared)
struct S {      // warning OPT003W: 'S' is 24 bytes; ordered by alignment it would be 16
    var a: u8   // note OPT003N: order the fields b, a, c
    var b: u64
    var c: u8
}
```

An enum is as large as its widest payload, so a payload is reported only when reordering lowers that maximum. Not reported: a union, an `@packed` record, an `ffi` or imported record, a generic record, a class with a base or a virtual method, a record with a field whose size is not known, and library code.

**Fix:** declare the fields in the order the note lists.

---

## Imports

### R068E: plain import reaches a file beside the importer

`'{util}' is not in any library or search directory; it is the file beside this one, which a plain import does not reach: write 'self::{util}'`

A plain `import util` looks only in the libraries and search directories ([Resolution Semantics](https://www.kairolang.org/docs/language/imports/#resolution-semantics)). None of them holds `util`, but the importing file's directory does. The import resolves to that file anyway, so the rest of the file still type-checks, with this error and a fix-it that inserts `self::`.

```kairo
// app/main.k, with app/util.k beside it
import util          // error R068E; fix-it: import self::util
```

**Fix:** apply the fix-it, or write `module::util` for a file at the module root.

---

### R069E: `cannot import 'module::{x}': this file is in no module`

`import module::x` resolves from the importing file's [module root](https://www.kairolang.org/docs/language/imports/#module-imports), the nearest directory at or above it that holds a `module.k`, and there is none. A note (R069N) says what is missing.

**Fix:** add a `module.k` (an empty one is enough) to the directory that should be the module root, or write `import self::x` for a file beside this one.

---

### R005E: `ambiguous module '{x}': both '{x.k}' and '{x/module.k}' are that module`

The one place the import looks holds both a file `x.k` and a library entry `x/module.k`, and each would be module `x`. The file answers, so the import does not also fail, but the layout is an error.

**Fix:** rename or remove one of the two.

---

### S089E: `'import module foo' is not a form of import`

`import module foo` (with a space) is not a form of import. Each import form looks in one place, where a file and a library entry with one name are already an error, so a form that forces the library entry does not exist. A fix-it deletes `module`, and the line is then read as a plain `import foo`.

**Fix:** apply the fix-it and pick the form for where `foo` is: `import foo` (a library or search directory), `import self::foo` (beside this file) or `import module::foo` (from the module root).

---

### S090E: `the destructor is spelled 'fn op finally(self)'; 'op delete' is not a destructor`

The [destructor](https://www.kairolang.org/docs/language/classes-lifecycle/#destructors---op-finally) is `fn op finally(self)`. `fn op delete(self)` (and `x.op delete()` in an expression) is an error with a fix-it that renames `delete` to `finally`.

**Fix:** apply the fix-it.

---

### S091E: `Kairo has no 'delete' expression`

Running a destructor and freeing memory are separate steps. Memory from `@create` is freed with `@destroy p` (the fix-it), which runs the destructor and returns the block to the allocator it came from. Memory C++ allocated is freed with `@cxx::delete p`, or `@cxx::delete [] p` for an array (the fix-it for `delete [] p`). `x.finally()` runs a local's destructor early without freeing anything ([Running cleanup early](https://www.kairolang.org/docs/language/classes-lifecycle/#running-cleanup-early)). See [Freeing memory](https://www.kairolang.org/docs/language/classes-lifecycle/#freeing-memory).

**Fix:** apply the fix-it, or use `@cxx::delete` for C++ memory.

### S098E: `expected 'new' or 'delete' after '@cxx::'`

`@cxx::` introduces C++'s own allocation forms, and only `new` and `delete` may follow.

**Fix:** write `@cxx::new` or `@cxx::delete`, or name the symbol without the prefix.

### S099E: a visibility modifier on something that is not a declaration

`a visibility modifier cannot be applied to {what}`. A visibility modifier applies to declarations only. On an expression, a statement, a type or the target of a global-allocator attribute it is rejected.

**Fix:** remove it, or move it onto the declaration.

### S100E: an invalid visibility group

`explicit visibility is not allowed inside a visibility group` / `annotations and attributes cannot be applied to a visibility group`. A module-level visibility group `pub { ... }` gives all its members one visibility and carries no annotations or attributes, and its members may not repeat a visibility. A note points at the group.

**Fix:** drop the member's visibility, and put annotations on the members.

### S101E: partial specialization of a function

`partial specialization is not allowed on functions; only classes, structs, and unions may be partially specialized`. A function has a primary template and explicit specializations only.

**Fix:** overload the function, or use a generic parameter list.

### S102E: a parenthesis that is never closed

`expected ')' to close ...`. A `(` for a call, an attribute argument list, `@set_global_allocator(` or another parenthesised construct has no `)`.

**Fix:** add the `)` and check for a missing comma.

### S103E: a generic attribute with no argument list

`expected '(' after '@name<...>'; the generic form is a call: '@name<T>(...)'`. An attribute written `@name<...>` is a call and needs an argument list.

**Fix:** add `()` or drop the generic arguments.


---

### SC149E: `a class cannot declare its own allocator ('op new')`

A `static fn op new` / `static fn op delete` pair would give a class its own allocator, which breaks the pairing every `@create` / `@destroy` and every C++ `delete` of a Kairo object relies on. Kairo does not allow it.

**Fix:** remove the operator; allocate from a pool through the [allocator interface](https://www.kairolang.org/docs/language/allocators/) (`@create(in: A) T(args)`), a scoped allocator, or `@set_global_allocator`.

---

### R016E: `ambiguous import: '{name}' names more than one non-function symbol`

One imported name refers to more than one thing that is not a function, for example two types imported from two modules. Functions merge into one overload set; other declarations cannot.

```kairo
import bar::Box
import baz::Box    // error R016E, reported here
```

When a Kairo import is involved, the error is reported at the import. When every candidate comes from C or C++ headers, it is reported where the name is used, as C++ does, and a note points at each candidate and says what it is (variable, typedef, struct, ...). Importing such headers is not an error by itself.

A header struct and a variable or function with the same name are not ambiguous: the name means the variable or function, and the struct can be named with `ffi "c" struct T`. See [Tags and ordinary names](https://www.kairolang.org/docs/language/c-cpp-calling/#tags-and-ordinary-names).

**Fix:** import one of the conflicting names under an alias (`import Foo::{Bar as FooBar}`), or import a header under an alias (`ffi "c++" import "a.h" as a`) and qualify the name.

---

### R058W: import cycle

`import cycle: {a.k -> b.k -> a.k}; a cycle hinders maintainability: no module on it can be read, built or tested without the others` (for a file that imports itself: `'{s.k}' imports itself; ...`)

Modules import each other in a cycle: `a` imports `b` and `b` imports `a`, a longer chain, or a file that imports itself ([Circular Dependencies](https://www.kairolang.org/docs/language/modules/#circular-dependencies)). The cycle compiles; the warning sits on the import that closes it, a note points at each import on the cycle, and a last note suggests a third module. For a self-import, a fix-it removes the import instead: a file sees its own declarations without importing itself.

```kairo
// a.k
import b::*
// b.k
import a::*    // warning R058W: import cycle: a.k -> b.k -> a.k
```

Under `-fno-import-cycles` the same diagnostic is the error **R058E** (`...; import cycles are disabled (-fno-import-cycles)`), and the build stops after parsing. `-Werror` promotes the warning; `-w` silences it.

**Fix:** move what both modules need into a third module that each imports.

---

## Access

### SC242E: `{kind} '{m}' of '{T}' is private` / `... is protected`

Using a `priv` member outside the file that declares its class, or a `prot` member outside that file and outside a subclass. Operators count: `a + b` uses `op +`. The fix-it makes the member `pub`.

### SC242E: `protected {kind} '{m}' of '{B}' is reached here through a '{X}', not through '{D}' or a class deriving from it`

A subclass `D` in another file used an instance `prot` member of its base through an object that is not a `D` (a `*B`, or a sibling subclass):

```kairo
class Counter derives Base {
    fn via_base(self, b: *Base) -> i32 { return b->hits }   // error SC242E
}
```

Reach it through `self` or another `Counter`, or make the member `pub`.

### SC242E: `this constructor of '{B}' is protected: a class deriving from '{B}' calls it only as a base initializer, not to build a separate '{B}'`

A subclass in another file built a standalone object with a `prot` constructor (`var b = Base(5)`). Only `Base::Base(self, ...)` at the start of the subclass's constructor may call it.

### SC162E: `'{X}' does not conform to '{I}': its '{m}' is not public, and its file declares no 'impl {I}'`

A `priv` or `prot` member satisfies an interface requirement only when its type's own file declares the conformance. Declare `impl I` on the type (or `extend X impl I` in its file), or make the member `pub` (the fix-it).

### R071E: a visibility keyword on an out-of-line definition

How visible a member is belongs to its in-class declaration: the class is the interface. An [out-of-line definition](https://www.kairolang.org/docs/language/classes-out-of-line/#rules) `fn C::m(...)` writes no `pub`, `prot` or `priv`; the member is as visible as the declaration in the class says, and with no keyword there it has the default. The note points at the in-class declaration.

```kairo
class C {
    pub fn m(self) -> i32
}
pub fn C::m(self) -> i32 { return 1 }   // error R071E
```

**Fix:** remove the keyword from the definition; the fix-it does. To change the member's visibility, write the keyword on the in-class declaration.


### R072E: a macro import written with an alias

A macro is bound under its own name. `as` renames a declaration at an import and does not apply to a macro import (`import Foo::mac! as m`).

**Fix:** drop the alias and invoke the macro by its own name: `import Foo::mac!`, then `mac!(...)`.

### R073E: an imported name defined differently by two headers

Two imported C or C++ headers define the same record or name and the definitions differ. A program sees one definition of each entity, so Kairo keeps one. The members of the other definition are not imported, and using one is this error. The note points at the definition Kairo kept.

**Fix:** import only one of the headers, put one of the definitions in a namespace, or give one of them a different name. Making the two definitions agree does not help: identical definitions in two headers are still an error (R001E).

### R074E: an out-of-line qualifier names a generic class without its type parameters

`'Inner' is generic: its out-of-line qualifier names its parameters too, as 'Inner<U>'`. Once one segment of an out-of-line qualifier names its type parameters, every generic segment must.

```kairo
class <T> Outer {
    pub class <U> Inner {
        pub fn f(self)
    }
}
fn <T> Outer<T>::Inner::f(self) { }    // error R074E
```

**Fix:** write the parameters after the name and declare them after `fn`: `fn <T, U> Outer<T>::Inner<U>::f(self)`. The fix-it adds the list.

### R075E: an out-of-line definition renames a type parameter of its declaration

`an out-of-line definition names the parameters of 'Pair' as 'Pair' declares them: expected 'A'`. The type parameters in an out-of-line qualifier are the names the declaration uses, in the same order. The note points at the declared parameter.

**Fix:** write the declared name; the fix-it does.

### R076E: an out-of-line definition does not declare the owner's type parameters after `fn`

`the type parameters of 'Box' are declared again after 'fn' in an out-of-line definition: 'fn <T> Box<T>::...'`. An out-of-line member of a generic type declares the owner's type parameters again after `fn`.

```kairo
class <T> Box {
    pub var v: T
    pub fn get(self) -> T
}
fn Box<T>::get(self) -> T { return self.v }    // error R076E
```

**Fix:** `fn <T> Box<T>::get(self) -> T`; the fix-it adds the list where the definition has none.

### R077E: one header defined two ways by two files' header lists

Two Kairo files of one program import the same C or C++ header, and the macros in effect before it differ between their header lists, so the header defines a record, function, enum or typedef differently for each file. A program sees one definition of each entity, so one of the two files would be built against a definition its own type check never saw. The error is at the definition, with notes at the other definition and at the macro defined differently for the two lists.

```kairo
// big.h:  #define BIG 1
// buf.h:  #ifdef BIG
//         typedef struct buf_s { char d[64]; } buf_t;
//         #else
//         typedef struct buf_s { char d[16]; } buf_t;
//         #endif
// f1.k
ffi "c" import "buf.h"            // buf_s is 16 bytes
// f2.k
ffi "c" import "big.h"
ffi "c" import "buf.h"            // error R077E: buf_s is 64 bytes here
```

**Fix:** give every file that imports the header the same macros before it: import `big.h` before `buf.h` in each of them, or define the macro in one header both import first.

### R052E: two declarations that are one to the backend

Two declarations whose types differ only in pointer kind (`*T` against `unsafe *T`), or in `usize` against its fixed-width integer where the target makes them one type, are one declaration to the backend, at any depth of a type. That covers `f(V<*P>)` beside `f(V<unsafe *P>)`, extensions of `V<*X>` and `V<unsafe *X>` that declare one member with one signature, `fn <> pick<*P>` beside `fn <> pick<unsafe *P>`, and two class specializations or two partial specializations over such patterns (`class <X> V<*X>` and `class <X> V<unsafe *X>`). Two partial specializations of one primary whose patterns are the same over renamed parameters are R029E, a redefinition. Partials with bounds or a `requires` clause are ordered by constraint and are not compared.

**Fix:** keep one of the declarations, or give them different names.

### I003E: `code generation refuses an access Kairo accepted ...`

An internal error: Kairo admitted a member access and code generation refused it. The error includes the underlying compiler's message. Please report it with the source; meanwhile making the member `pub` works around it.

---

## Members

### SC259E: `'&null' cannot be stored in '{T}': a safe pointer is never null`

`&null` where a value lands in a safe pointer `*T`: a variable's or field's initializer, an assignment, an argument, a default argument, a `return`, a struct literal's field, an `if` arm or the fallback of `??`. A `*T` always points at something ([Pointers](https://www.kairolang.org/docs/language/pointers/)).

```kairo
var p: *i32 = &null        // error SC259E
fn give() -> *i32 { return &null }   // error SC259E
```

The note points at the declared type of the variable, field, parameter or return and names both ways out; the fix-it makes that type nullable (`*i32?`). A call through a `fn` value has no declaration to point at, and gets the note alone. Comparing a `*T` with `&null` is not this error.

**Fix:** declare the pointer `*T?` if it may be absent (its null is `null`, and `&null` converts to it), or `unsafe *T` for a raw pointer that may hold the null address.

### SC151E: `'{f}' is a named function declared in a body, and cannot use '{x}' from the function around it`

A function declared inside another function's body (a local `fn`, or a method of a local class) uses a local, a parameter, `self` or a `static` local of an enclosing function. A named function captures nothing ([Closures vs Inner Functions](https://www.kairolang.org/docs/language/closures/#closures-vs-inner-functions)). Each use is reported once, by the innermost function that makes it.

```kairo
fn outer() -> i32 {
    var x = 10
    fn inner(y: i32) -> i32 { return y + x }   // error SC151E
    return inner(1)
}
```

The note points at the binding.

**Fix:** pass the value as a parameter, or use a closure.

### SC243W: `nested type '{N}' of '{T}' is named without a qualifier; write 'Self::{N}' so it reads as a member`

A nested type, type alias (`type alias '{N}'`) or associated type (`associated type '{N}'`) of the enclosing type, named bare inside its body. It is legal, the one exception to [Members always need a qualifier](https://www.kairolang.org/docs/language/classes/#members-always-need-a-qualifier), but nothing at the use says the name is a member. Warned in type and expression position, in a class, struct, union or interface body, an `extend` block, an out-of-line `fn Type::method` and a closure in any of those.

```kairo
class Tree {
    struct Node { var value: i32 }

    fn root(self) -> i32 {
        var n = Node { value: 0 }   // warning SC243W: write 'Self::Node'
        return n.value
    }
}
```

The note points at the declaration, and a fix-it inserts `Self::`. Only the innermost type counts: inside a nested type, its own name and the members of the type around it are not warned. Nested modules are not warned.

**Fix:** write `Self::Node`.

### SC247E: `'{f}' is a static requirement; it takes no 'self' and is called through the type, not a value`

A static [interface requirement](https://www.kairolang.org/docs/language/interfaces-requirements/) (one with no `self`) called through a value: `y.make(2)` on `y: T` with `<T impl I>`. The same error reads `static extension member` for a static method added by an [`extend`](https://www.kairolang.org/docs/language/extends/) block. A requirement dispatches on the type, so a value names nothing to call it on. A plain class's `static` method called through a value is not an error.

```kairo
interface I { fn make(x: i32) -> i32 }

fn <T impl I> f(y: T) -> i32 {
    return y.make(2)    // error SC247E: write 'T::make(2)'
}
```

The note points at the declaration, and a fix-it replaces the receiver with its type: `T::make(2)`.

**Fix:** call it through the type.

### SC115E: `@implicit` on something that is not a conversion operator

`'@implicit' applies only to a conversion operator: 'fn op as (self) -> T' in a type's body or an extension`. `@implicit` lets the compiler apply an `op as` where its exact result type is wanted; it means nothing on any other declaration.

**Fix:** remove `@implicit`, or put it on an `op as`.

### SC340E: a conversion is declared in more than one place

`the conversion from 'Feet' to 'i32' is ambiguous: ... both declare it`. An `op as` to one target type may be declared in the type's body or in an [extension](https://www.kairolang.org/docs/language/extends/#what-extends-can-add). When the body and an extension the file sees both declare it, or two extensions do, nothing ranks one above the other: a member is never replaced by an extension a file happens to import. The use is an error, with a note at each declaration; each declaration alone is not.

```kairo
struct Feet {
    var v: i32
    fn op as (const self) -> i32 { return self.v }
}

extend Feet {
    fn op as (const self) -> i32 { return self.v * 12 }
}

var n = Feet{v: 1} as i32       // error SC340E: the body and an extension both declare it
```

**Fix:** keep one of the two, or stop importing the file whose extension adds the second. A named method (`fn to_inches(const self) -> i32`) never competes with a conversion.

### SC343E: a conditional extension's member is used from unconditional code of its own file

`this uses a member of an extension that exists only where 'cxx::std::string' is declared, from code that exists everywhere; move the use into an extension with the same 'requires' clause`. An extension whose `requires` clause asks `__builtin_is_declared<P>()` [exists only in the files that declare `P`](https://www.kairolang.org/docs/language/extends/#extensions-that-exist-only-where-a-name-is-declared). When its own file does not declare `P`, the rest of that file exists in every build, including one where no file declares `P`, so it cannot use the extension's members. The note points at the extension.

```kairo
extend string requires __builtin_is_declared<cxx::std::string>() {
    pub fn to_cxx(const self) -> cxx::std::string { ... }
}

pub fn len(const s: string) -> usize { return s.to_cxx().size() }      // error SC343E
```

**Fix:** put the use in an extension with the same `requires` clause, or import the header in this file.

## Inheritance

### SC353E: a class derives a type that cannot be its base

A class [derives](https://www.kairolang.org/docs/language/classes-inheritance/) classes: a Kairo class, or a class or struct of an imported C++ header, that is not `final`. Nothing else can follow `derives` on a class: not a primitive, an enum, a union or a Kairo struct, and not an interface, which a class conforms to with `impl`. The note points at the declaration of the type named as the base.

```kairo
interface Shape { fn area(self) -> f64 }
final class Sealed { }
struct Point { var x: i32 = 0 }

class A derives i32 { }      // error SC353E: 'i32' is not a class
class B derives Shape { }    // error SC353E: an interface; write 'class B impl Shape'
class C derives Sealed { }   // error SC353E: 'Sealed' is final
class D derives Point { }    // error SC353E: a struct
```

**Fix:** derive a class that is not `final`; conform to an interface with `impl`; hold a struct as a field.

## Generics

### R051E / R025E: `'{op}' on '{T}' needs a bound that declares '{requirement}'`

A generic body uses an operator, a conversion or an interpolation on a value of a type parameter that nothing grants. The body is [checked once against its bounds](https://www.kairolang.org/docs/language/generics/#type-parameter-constraints), so the error is at the use, in the generic, whatever the generic is later used with. R051E when the parameter has no bound at all (a note points at it: `'T' is declared with no bound`); R025E, ending `; none of the bounds of 'T' does`, when it has bounds and none declares the requirement. The forms: `'==' on 'T' needs a bound that declares 'op =='` (`!=` names `op !=` or `op ==`, a relational `op <=>`, `+` `op +=`, `+=` `op +`), `'===' on 'T?' compares the values with 'op ==', so it needs a bound on 'T' that declares 'op =='`, `'as string' on 'T' needs a bound that declares 'op as' returning 'string'`, and `formatting a 'T' needs a bound that declares 'fn repr(self) -> string' or 'op as' returning 'string'`.

The note points at the parameter, or at what looks like a bound and is not one: an `X impl I` on one side of `||` or under `!` in the `requires` clause, or the condition of an enclosing `eval if` that tests the parameter.

```kairo
fn <T> eq(a: T, b: T) -> bool = a == b              // error R051E
interface Same { fn op ==(const self, other: Self) -> bool }
fn <T impl Same> eq2(a: T, b: T) -> bool = a == b   // ok: the bound's 'op =='
```

A null test on a `T` (`t?`, `t == null`) is the ordinary "is not nullable" error: a `T` is never null.

**Fix:** bound the parameter with an interface that declares the operator, or take the value at its concrete type.

The same pair reports a type parameter passed to a bounded generic without the bound: `'{f}' needs '{T}' to implement '{I}'`, at the call, with a note at the callee's bound. R051E carries a fix-it adding `impl {I}` to the parameter. A bound that derives `{I}` meets it, and a forwarded pack (`print_all(args...)`) is held to the same rule per element.

```kairo
fn <T impl Named> one(x: T) -> string = x as string
fn <T> fwd(x: T) -> string = one(x)                  // error R051E
fn <T impl Named> fwd2(x: T) -> string = one(x)      // ok
```

### SC257E: `a value of type '{T}' can only be matched by a binding, '_' or 'default' (with a 'where' guard)`

A `match` pattern other than a binding or `_` on a value of a type parameter. No bound gives `T` variants, fields or values a literal could equal; a note points at the parameter.

**Fix:** bind the value and test it in a `where` guard through a bound's requirement, or match on a type whose variants are known (a generic ADT `Rep<T>` is fine).

### SC162E: `'{X}' does not conform to '{I}'`, in an instance a generic reached

A bound is checked where it meets a concrete argument, including in an instance that only another generic's body asks for: `outer<Metric>` calling `inner(Wrap<T> { item: a })` instantiates `inner<Wrap<Metric>>`, and its `U impl Named` bound is checked with `U = Wrap<Metric>`. The error is at the use that started the chain, the one written in your code. Notes name the bound and the missing requirement, then one note per step of the chain, innermost first, at the call in the generic's body that needed the instance:

```kairo
pub fn <U impl Named> inner(a: U) -> i32 { return a.name_len() }
pub fn <T impl Scalable> outer(a: T) -> i32 {
    return inner(Wrap<T> { item: a })      // note: in instantiation of 'inner<Wrap<Metric>>' required here
}
fn main() -> i32 {
    return outer(Metric { base: 3 })      // error SC162E: 'Wrap<Metric>' does not conform to 'Named'
}
```

A chain longer than five steps shows the innermost three, a note counting the steps left out, and the outermost two. `--cmax-generic-backtrace=N` changes the five; `0` shows every step. An instance that fails is reported once, at the first use that needs it.

**Fix:** make the argument conform (an extension can add the missing member to `Wrap`), or bound the outer generic so the call cannot be made with it.

### SC158E: `cannot decide whether a partial specialization of '{X}' applies to these arguments`

A [partial specialization selected by `requires`](https://www.kairolang.org/docs/language/requires/#partial-specializations-selected-by-requires) matches an instantiation by its pattern, but its clause needs something the compiler does not compute while choosing (the `sizeof` of a struct, an `eval` function). It is not chosen, and the use is an error; a note points at the partial. The error is also reported at a type that names a member of an instantiation whose partial is selected by a conformance (`Pick<A, S>::Member`) when the argument does not meet that conformance; the note points at the conformance. Two partials that both apply with neither more specialized are `ambiguous partial specializations of '{X}' for these arguments` (SC157E).

**Fix:** select by the pattern instead, test a builtin type's size, or name the member in an expression where the argument conforms.

### SC228E: `every overload in the 'where' dispatch of '{f}' must have the same {what}; they compile to one function`

Besides the return type and `const self`, a [`where` group of generic functions](https://www.kairolang.org/docs/language/where/#fallback-requirement) must agree on its type parameters' names and its bounds (`generic parameter names`, `bounds`). A second overload with no `where` clause is R029E, a redefinition.

### SC160E: `instantiation depth exceeds {n}: ...`

Each instance a generic body reaches can reach more. A chain that never ends, such as a function that calls itself with its argument wrapped once more, is reported once it is longer than `--cmax-generic-depth` (128 by default), at the use that started it. The message names the first three and the last three instances of the chain, and a note points at the call that would have gone one step deeper.

```kairo
pub fn <T> f(x: T) -> i32 {
    return f(Wrap<T> { item: x })   // note: 'f<Wrap<...<i32>...>>' is required here, instantiation 129 of the chain
}
fn main() -> i32 {
    return f(1)   // error SC160E: instantiation depth exceeds 128: 'f<i32>' -> 'f<Wrap<i32>>' -> ...
}
```

A pointer to the class itself at a bigger argument (`var p: *L<Wrap<T>>` in `L<T>`) is reported the same way, although following a pointer instantiates nothing.

**Fix:** end the recursion at a fixed type (dispatch on a value instead of a type, or stop wrapping), or raise the limit with `--cmax-generic-depth=N` when the chain is finite and just long.

### SC351E: a class derives its own type parameter in a form that is not supported

`'Hooked' cannot derive its type parameter 'A': {why}`. A generic class may [derive one of its own type parameters](https://www.kairolang.org/docs/language/classes-inheritance/#deriving-a-type-parameter); its body is checked once, against what the parameter's `derives` bound promises. The form is accepted when the parameter belongs to the class itself and is a type parameter (no pack, no value, no `: type`), has exactly one `derives` bound naming a class, is the class's only parameter base, and the edge is not `virtual`. The base is built by its default constructor, so a base initializer `A::A(self, ...)` cannot be written (`a base initializer for the type-parameter base 'A' is not supported yet: ...`), and the class cannot write its own `@copy` or `@move` constructor (`= default` or none is fine). The note points at the parameter.

**Fix:** give the parameter a class bound (`<A derives Base>`), or derive the class you mean directly. To pass constructor arguments to the base, derive a concrete class.

### SC352E: this type cannot be the base a generic class derives through its type parameter

`'Hooked<Sealed>' cannot derive 'Sealed': {why}`. `class <A derives Base> Hooked derives A` derives its argument, so `Hooked<X>` needs `X` to be a class that can be derived from: not `final`, with a default constructor. `X` must also leave the members of `Base` in place: it may override a `virtual` and add overloads, but a field with the name of one of `Base`'s, or a method with the name and parameter types of a non-virtual one, would be found first in each instance while the body was bound to `Base`'s. If `X` has a virtual destructor, `Base` must have one. The error is at the use; the note points at the base clause.

```kairo
final class Sealed derives Base { }
var h = Hooked<Sealed>()        // error SC352E: 'Sealed' is final

class Shadow derives Base { pub var n: f64 = 0.0 }   // Base has a field 'n'
var s = Hooked<Shadow>()        // error SC352E: 'Shadow' declares a field 'n' that hides Base's
```

**Fix:** use an argument that can be derived from: remove `final`, give it a default constructor, or rename the member that hides the bound's.

### S106E: a pack declared with '...' after its name

`a pack is declared with '...' before its name: '...T'`. A pack is declared with `...` before its name, in a generic parameter list (`<...T>`) and in a pack parameter (`...xs: T`). `<T...>`, `xs: T...`, `xs: ...T` and `xs...: T` are this error. The fix-its write the `...` before the name and remove the stray one, and the declaration is read as the fixed spelling. See [Pack expansion and forwarding](https://www.kairolang.org/docs/language/functions-parameters/#pack-expansion-and-forwarding).

### S107E: a pack expanded with '...' before it

`a pack is expanded with '...' after it: 'T...'`. A type pack, and a value pack passed as a call argument, is expanded with `...` after it: `Box<T...>`, `fn(T...)`. `Box<...T>` is this error. The fix-its remove the `...` and write it after the type, and the type is read as the expansion. The same holds for a call argument: `f(...args)` is this error, with fix-its that write `f(args...)`.

### S108E: '..' where a pack needs '...'

`'..' is a range; a pack is declared with '...' before its name: '...T'` / `'..' is a range; a pack is expanded with '...': 'T...'`. In a generic parameter list, a generic argument list and a parameter, `..` is read as the pack's `...`: `<..T>`, `xs: ..T` and `Box<T..>` are this error. The fix-it writes `...` where it belongs. In an expression `xs..` is an open range.

### S109E: a macro defined in an `eval if` branch decided after macros expand

`macro 'WORD!' is defined in an 'eval if' branch that is decided only after macros are expanded`, with a note at the part of the condition the preprocessor cannot decide. Macros expand before an `eval if` is folded, so a macro in a branch whose condition reads an `eval` constant, a comparison, a type fact, or (in a file with an `ffi` import) a name a header may define would exist whether or not the branch is kept. A condition of `true`, `false`, `!`, `&&`, `||`, parentheses and `defined!` is decided in time ([`eval if`](https://www.kairolang.org/docs/language/eval/#eval-if)).

```kairo
eval if sizeof usize == 8 {
    macro WORD! { 8 }           // error S109E
}
```

**Fix:** define the macro outside the branch and select its value with an `eval` constant, or test the condition with `defined!` and literals only.

## Compile-Time Values

The errors of [array lengths and generic value arguments](https://www.kairolang.org/docs/language/generics/#computed-lengths-and-arguments) that are computed at compile time.

### SC192E: `an array length can call only 'eval' functions; '{f}' is not 'eval'`

A length or value argument is computed at compile time, so a function it calls must be `eval`. A note points at the function; when it is yours, the fix-it adds `eval`. (`a generic value argument can call ...` is the same for an argument.)

### SC183E: `'{T}' cannot be the type of a generic value parameter: {why}`

An [eval class](https://www.kairolang.org/docs/language/generics/#eval-classes-as-value-parameters) used as a value parameter's type must be structural: `{why}` names the first field that is not `pub`, is `mutable` or points to mutable memory (through nested fields: `its field 'inner' is a 'Hidden', and its field 'secret' is not 'pub'`), or the first of its constructors that is not `eval`, or a destructor. A note points at it.

### SC132E: a declaration-scope `eval if` depends on a type parameter

An [`eval if`](https://www.kairolang.org/docs/language/eval/#eval-if) outside a function body chooses which declarations exist. A generic's members are the same for every instance, so they cannot differ from one instance to another. A condition that reads a type parameter (`is_trivially_copyable!(T)`, `sizeof T`) would need exactly that.

```kairo
class <T> Holder {
    eval if is_trivially_copyable!(T) {   // error SC132E: depends on T
        var fast: T
    } else {
        var slow: *T
    }
}
```

A condition inside a generic that names no parameter (`is_trivially_copyable!(Plain)`, `sizeof usize < 8`) is decided once, after types are resolved. The note (SC132N) spells the partial specialization to write instead.

**Fix:** select a type: declare each member set as a partial specialization chosen by a `requires` clause (`class <T> Holder<T> requires <condition>`). In a function body an `eval if` on a type parameter is decided per instantiation and needs no change.

### SC341E: `__builtin_is_declared` is not written as a query of one path

`'__builtin_is_declared' is written '__builtin_is_declared<path>()': {why}`. [`__builtin_is_declared<P>()`](https://www.kairolang.org/docs/library/core/intrinsics/#__builtin_is_declared) asks whether the path `P` names a declaration in the file the call is written in. `P` is a path of plain names between `<` and `>`, and the call takes no arguments. A template is named without its arguments; a pointer, an array or a function type is not a name. Declaring a function with that name is the same error.

```kairo
eval HAS = __builtin_is_declared<cxx::std::vector<i32>>()   // error SC341E
eval HAS = __builtin_is_declared<cxx::std::vector>()        // ok
```

A path that names nothing is not an error: the answer is `false`.

### SC342E: `__builtin_is_declared` is asked where its answer cannot be used

`'__builtin_is_declared' cannot be used here: {why}`. The answer belongs to one file, so it cannot decide the condition of an `eval if` in a type's body (a type has one list of members in every file that sees it), and in an extension's `requires` clause it must be a whole operand of the `&&` chain, not under `!` or `||`. An extension whose clause asks it cannot declare `impl`.

```kairo
class Text {
    eval if __builtin_is_declared<cxx::std::string>() {     // error SC342E
        fn to_cxx(const self) -> cxx::std::string { ... }
    }
}

extend Text requires __builtin_is_declared<cxx::std::string>() {   // ok
    fn to_cxx(const self) -> cxx::std::string { ... }
}
```

---

## Not Yet Supported

### SC116E: a feature is not yet supported

The construct is part of the language but the current compiler does not handle it yet. The message names it:

```
{what} is not yet supported
```

It is reported for:

- `for ... in` over a Kairo `string` (`iterating a string is not yet supported`); vectors, sets, maps, slices, arrays and ranges work
- `label!` and `jump!` in user code
- `x.finally()` on a fixed-size array, a local of an `eval fn`, the variable of a C-style `for`, a call inside a `finally { }` block, or a whole assignment inside a `finally { }` block to a local `finally()` may have ended (`finally() on 'x': ... is not supported yet`)
- matching a string against a pattern that isn't a string literal or a constant initialized with one
- matching a record value against a literal-style pattern
- an initializer on an `eval` array-typed field (`eval E: [i32; 2] = [1, 2]`)
- in a constructor that initializes a `const` field or a field without a default: a constructor with an expression body; `try`, `finally`, an `inline` block, `label!` or `jump!` before the last such initialization; a `static` or array local declared before it and used after it
- a vector, set, map or f-string in an `eval` context (`a vector in an eval context is not yet supported`); a string literal is fine
- an array length computed by C++ from an `eval` constant of the field's own class (`an array length computed by C++ from 'J', an 'eval' constant of the field's own class, is not supported`): inside its own body the class is incomplete. A note points at the constant; the fix-it moves it to module scope
- an array length or generic value argument that calls an `eval fn` (or reads an `eval` constant computed by one) in a declaration's type, a field or a signature (`... is not yet supported in a declaration's type; write it inside a function body, or make the constant fold`); inside a function body it is accepted
- a generic value parameter whose type is neither an integer nor an eval class (`<eval B: bool>`)
- a generic record's field default that reads another field
- an attribute applied to an expression other than `@create T(args)` and `@destroy p`, which compile (`the expression attribute '@likely' is not yet supported`); the initializer form `@create T{...}` is rejected too
- `@unreachable`, and a user-defined attribute macro (`the attribute macro '@trace' is not yet supported: attribute macros are not expanded yet`)
- building or matching a [pack-expanded variant](https://www.kairolang.org/docs/language/enums-adt/#variadic-enums) at a type that depends on a generic parameter, and a pack-expanded variant's field whose type is built from the pack (`e: *E`)
- naming the panic result type `Panic<T, E...>` in source (`a panic result type cannot be named yet`): a panicking call's result is handled with `try` or propagated, not stored
- keeping a panic result in a variable (`a stored panic result is not yet supported`), such as `var copy = e` for a bare `catch e`'s binding (re-panicking it with `panic e` is fine), and a function type whose panic set names a generic parameter
- a call of a panicking `op []` that returns a pointer (`a call of a panicking place operator ('op []' returning a pointer) is not yet supported`), a cast through a panicking `op as` (`a call of a panicking 'op as' is not yet supported`), and `===` through a panicking `op ==`. Any other panicking operator is called like a function, its derived forms (`!=` from `==`, `<` from `<=>`, `+=` from `+`) included
- a method that implements two interface requirements, or overrides a method and implements a requirement, whose panic sets differ (`a method meeting both 'Source::read' and 'Stream::read', whose panic sets differ, is not yet supported`), with a note at each. Equal sets, written in any order, are fine
- a panicking interface requirement whose result names `Self` (`fn add(const self, o: Self) panic(E) -> Self`: `a panicking interface requirement whose result names 'Self' ('add') is not yet supported`); a requirement with a concrete result works, through a bound too
- a generic `panic` closure, a `panic` `async` function or closure, and a `panic` statement or a call that may panic inside such a body (bounded and unbounded generics are [supported](https://www.kairolang.org/docs/language/panic/#generic-functions))
- a [generator that may panic](https://www.kairolang.org/docs/language/panic/#generators) with an inferred set, called outside the header of a `for` loop (`a call of a generator that may panic, outside the header of a 'for' loop, is not yet supported`), or used as a value, a `panic` generator that is an interface requirement, a `virtual` method or an `eval` generator, and a generator whose panic set names a generic parameter
- a call whose callee's panic set names a generic parameter the call does not bind (no bound declares the requirement it calls)
- a `fn`, class, struct, union or enum declared in a function body that uses a generic parameter of the function or class around it (`'echo' is declared in a body and uses 'T', a generic parameter of 'wraps'; that is not yet supported`); a note points at the parameter. One that is generic in its own right, or names no outer parameter, compiles
- an `extend` in a function body
- a Kairo definition of a C++ constructor, destructor, function template or member of a class template (write it in C++)
- an `ffi` block in a function body (`an 'ffi' block in a function body is not yet supported`), a context binding (`x as var r { }`: `a context binding ('as var') is not yet supported`), a `test "name" { }` block (`a 'test' block is not yet supported`), and a pack expansion over a pattern, `Box<T>...`, `[T]...` or `*T...`, in a pack parameter's type (with or without the trailing `...`) or a type argument (`a pack expansion over a pattern is not yet supported`, with a note at the pack)
- [`where` dispatch](https://www.kairolang.org/docs/language/where/) on a generic function with a pack parameter, a `virtual` or `override` method, an `extend` member, an operator, a constructor, an out-of-line definition, a forward declaration, a generator, an `async` function, a variadic function, or an overload with a default argument (`'where' dispatch on a generic function with a pack parameter is not yet supported`)

It means "not yet supported", not "invalid": the code is correct Kairo that the current compiler cannot build.

```kairo
struct P { var x: i32  var y: i32 }

fn by_name(p: P) -> i32 {
    var {x, y} = p        // error SC116E
    return x + y
}
```

> [!NOTE]
> For struct destructuring, read the fields one by one: `var x = p.x`.

**Fix:** rewrite around the construct for now. See [Status](https://www.kairolang.org/docs/status/).

---

## Scripts

The errors of [script mode](https://www.kairolang.org/docs/language/modules/#scripts): a file with top-level statements and no `fn main`.

### `script variable '{x}' is read before the line that gives it a value has run`

A top-level variable whose initializer is not a constant gets its value at its own line. Reading it in the top-level code above that line, or in its own initializer, reads a value that does not exist yet. A note points at the line.

```kairo
import std::io::println

fn load() -> i32 { return 1 }

println(f"{count}")      // error: read before its line
var count = load()
```

**Fix:** move the read below the line, or give the variable a constant initializer.

### `'{f}' reads script variable '{x}' before the line that gives it a value has run`

A top-level call, made above `x`'s line, of a function in the file that reads `x` on every path. Notes point at the read and at the line. A function that reads it only on some path, or through another function, is not reported: that read is checked when it runs, and stops the program with `script variable '{x}' used before its line ran ({file}:{line})`.

**Fix:** call the function after the line.

### `this 'jump!' crosses the line that gives script variable '{x}' its value`

A top-level `jump!` whose path passes over a line whose initializer runs there: forward, the initializer would be skipped while the reads after the label assume it ran; back, it would run again. Notes point at the line and at the label. (A `jump!` written by the user is also [SC116E](#sc116e-a-feature-is-not-yet-supported) for now.)

### `a file with 'fn main' cannot also have top-level statements; 'main' is where the program starts`

The statements would never run. A note points at `main`.

**Fix:** move them into `main`, or delete `main` to make the file a script.

### `a top-level statement runs only in the program's root file; this file is imported as a module`

Only the file the program starts from runs top-level statements. An imported module, or a `.k` file included from C++, runs none.

**Fix:** move the statement into a function, or into the file the program starts from.

### `two script files in one program: '{a}' and '{b}' each run top-level statements as 'main'`

Every command-line input may be a script, and each script is a `main`, so two in one link are two programs. Reported at the second script's first statement, with a note at the first's. Compiling them with `-c` and no link is not an error.

### `a top-level 'return' gives the program's exit status, an integer; this value is a '{T}'`

A top-level `return` returns from the script's `main`: bare it returns `0`, and a value must be an integer.

### `'{x}' redefined`

A name defined twice in one scope; at the top level that includes two bindings of one name, whatever keyword declares each (`static count` and `var count`). A note points at the first. When both are file-scope bindings, a fix-it renames the second to the first free `{x}2`, `{x}3`, ...; a duplicate field or local gets the error and the note only.

---

## Control Flow

### SC003W: unreachable code

Message: `unreachable code; the statement above always transfers control out of this block`

A statement can never run because the one before it in the same block always leaves: a `return`, `break`, `continue`, `panic` or `jump!`; a call to a function that returns `!`; an `if` with an `else` whose every branch leaves; an exhaustive `match` whose every arm leaves; or an infinite `loop` / `while true` that no `break` exits.

```kairo
fn stop() -> ! { loop { } }

fn f(c: bool) -> i32 {
    if c { return 1 } else { return 2 }
    return 3         // warning SC003W
}

fn g() -> i32 {
    stop()
    return 0         // warning SC003W
}
```

One warning covers the whole dead run of statements, up to the end of the block or the next `label!` (a `jump!` target makes what follows it reachable again). A note points at the statement that leaves. A `return` inside a closure ends only the closure, so code after the closure is not affected. A `match` arm that can never match is reported separately, as SC121E.

The top level of a [script](https://www.kairolang.org/docs/language/modules/#scripts) is a block too: code after a top-level `return` is reported. A declaration between the statements (a function, a type, a binding with a constant initializer) is never dead code and is left out of the warning and its fix-it; the dead code after it gets a warning of its own.

**Fix:** delete the dead statements (the fix-it does), or move them above the statement that leaves. See [Control Flow](https://www.kairolang.org/docs/language/control-flow/).

---

## Const Lint (opt-in)

These warnings are off by default. Turn them on with `-Wconst-self`. Each comes with a fix-it, so a whole tree can be updated in one pass.

### SC273W: a method never mutates `self`

Message: `method '{f}' never mutates 'self'; declare it 'const self'`

The method takes `self`, but nothing in its body changes the object. Every use of `self` reads a field, calls a `const self` method, or passes the object somewhere it is only read. A call to another method of the same file that this warning also finds counts as a read: the methods are decided together.

```kairo
class Counter {
    var n: i32 = 0

    fn get(self) -> i32 { return self.n }      // warning SC273W
    fn twice(self) -> i32 { return self.get() * 2 } // warning SC273W: get() only reads
    fn bump(self) { self.n += 1 }              // no warning: writes self.n
}
```

No warning for a method that writes a field, calls a method that is not `const self` and is not found const-able itself, takes `&self`, or uses `self` inside a closure. Also none for a constructor, `op finally`, an assignment operator, a `virtual` or `override` method (or any method of a class with a polymorphic base), a method of a type or extension that implements an interface, a generic method or a method of a generic type, and an out-of-line definition.

**Fix:** write `const self` (the fix-it inserts `const`).

### SC274W: an `@inout` parameter is never mutated

Message: `'@inout' parameter '{x}' is never mutated; declare it 'const'`

`@inout` tells callers the function may change the argument, so each caller has to pass a mutable place. This body only reads it. `const` passes the argument without a copy too, and a caller may then pass a constant or a temporary.

```kairo
fn total(@inout xs: [i32]) -> i32 {   // warning SC274W
    var s = 0
    for x in xs { s += x }
    return s
}
```

A by-value parameter of a copyable record type that is never mutated is SC224W, which is on by default. A MOVE record is exempt, since taking ownership is the point of the parameter, and so is a trivially copyable record:

```
parameter 'x' is never mutated; declare it 'const'
```

The fix-it adds `const`. For a `priv` function or one local to another function the parameter is then passed as `const T&` either way, because the compiler already infers it. For a function other files can call (`pub`, `prot`, `internal`, `ffi`) the written by-value form is kept, so adding `const` is what makes the parameter a reference. See [How `x: T` is passed](https://www.kairolang.org/docs/language/functions-parameter-modes/#how-x-t-is-passed).

**Fix:** replace `@inout` with `const` (the fix-it does), then drop the `&` at each call: `total(&v)` becomes `total(v)`. The fix-it edits only the declaration, so the calls report an error until they are changed.

---

## Generators


### SC290E: a destructor cannot be `eval`

`eval fn op finally` is rejected: a compile-time object is never destroyed.

### SC291E: a constant index past a fixed array's extent

`index {k} is out of range for '[T; N]', which has N elements`. A constant index into a fixed array is checked at compile time; valid indices are `0..N-1`.

### SC292E: a kind bound is not met

`'T' is not a class, so it cannot be 'T'`. A generic parameter bounded `: class`, `: struct`, `: enum` or `: union` was given an argument of another kind. The note points at the bound.

SC249E also covers a by-value parameter, return or field of an abstract class, and SC227E a by-value parameter of a record that is only forward-declared.

### SC111E: `yield` where nothing can yield

`yield` is allowed only in a function declared `-> yield T`. It is an error outside a function, inside a closure, or in a function with any other return type.

```kairo
fn count() -> i32 {
    yield 1          // error SC111E
    return 0
}
```

**Fix:** declare the function `-> yield T`, or remove the `yield`. See [Generators](https://www.kairolang.org/docs/language/functions-generators/#generators).

### SC112E: this kind of function cannot be a generator

`main`, constructors, destructors (`op finally`), `eval` functions, C-variadic functions, and functions returning `!` cannot be declared `-> yield T`.

```kairo
fn main() -> yield i32 { }   // error SC112E
```

**Fix:** move the sequence into a separate `-> yield T` function and call it from here.

---

## Moves, Loops and Foreign Blocks

### SC052E: a value is used after being moved

`'h.p.a' is used after being moved`. The storage does not have to be a whole variable: a field, a field of `self`, what a pointer points at, or a container an element was moved out of. The notes say where the move happened:

- `'x' was moved here, into 'a'`: a move in the same function.
- `by the call to 'take_a'`, with a second note at the move inside that function: the function returned while a part of `self`, of an `@inout` argument or of a pointee was still moved-from.
- `by the call to 'push', when it returns true` (or `when it does not return null`, `when it panics`): the function moves only on that outcome, and the use is on a path where it happened.
- `by the call to 'native', whose body cannot be read and is taken to move it`: a function with no body. Write its parameter `@move` if it takes the value, or `const` if it only reads it.
- `by the call to 'steal'`, with a note in a C++ header: the C++ body moves out of a `T&` or `T*` argument.

Assign a new value to the storage before using it again. See [Moves](https://www.kairolang.org/docs/language/moves/#moving-a-part).

### SC298E: a loop binder the `op in` does not bind

`'for *p' does not bind what 'op in (self)' yields: 'i32' binds only 'for p'; to bind a pointer to the element, declare 'op in (self) -> yield *i32'`. What a type's `op in` yields decides which loop binders are allowed; the fix-it rewrites the binder to the nearest allowed one. See [Iteration: `op in` and loop binders](https://www.kairolang.org/docs/language/operator-overloading/#iteration-op-in-and-loop-binders).

### SC299E: the two iteration forms yield different kinds

A type's `op in (self)` and `op in (const self)` must both yield values, both `*T`, or both `unsafe *T`.

### S096E: `'unsafe' comes before 'const' in an address-of`

`const unsafe &x` is written `unsafe const &x`, the order of the type it makes (`unsafe *const T`). The fix-it swaps the two words.

### S095E: an inline foreign block in a language Kairo does not embed

`'inline "c++"' is not part of Kairo: declare the code in a header and import it with 'ffi "c++" import'`. Only `inline "asm"`, inside `unsafe`, is an inline foreign block.

### SC300E: a `requires` clause does not hold

`'Dog' implements 'Named' and 'Dog' derives 'Base'` ... `this is false for T = i64`. A declaration was used with arguments for which its `requires` clause is false. The note says which part of the clause is false and why.

### SC301E: a `const` argument to a `@move` parameter

`'a' is const, so it cannot be passed to a '@move' parameter`. A `@move` parameter takes the value out of its argument, which a `const` binding does not allow. Pass a non-const value, or a copy. The same holds for `cxx::std::move(x)` of a const place whose type cannot be copied (an element of a const container, a const binding, a field of `const self`).

### SC302E: a copy the class cannot make

`'Box' cannot be copied here: ... its copy constructor takes a non-const 'other' (C++ 'Box(Box&)') and it has no move constructor`. A class whose `@copy` constructor takes a non-const `other` is copied from a `const` object, assigned a temporary, returned, or put in a C++ container. The fix-it writes `@copy fn X(self, const other: Self)`.

### CL002E: a C++ template instantiated from this Kairo code does not compile

`instantiating function template specialization 'count_of<Bag>' here does not compile in C++: no member named 'count' in 'Bag'`. The error is placed at the Kairo call; the reason is the message from instantiating the imported C++ template, and its location in the header is a note. `--diag-cxx-chain` prints every instantiation step. C++ reports a failing instantiation once, at its first use.

### SC303E: a local is used after `finally()`

`x.finally()` ran the local's destructor, and something reads, calls or assigns `x` afterwards on a path from the call (`use of finalized value 'x'`). Assigning the whole local a new value is not a use: it builds a new object there. Writing a part of it is. The note points at the `finally()` call. Move the use before the call, or declare a new local for the new value.

### SC304E: a local is finalized twice

A second `x.finally()` is reached on a path where the first already ran (`'x' already finalized`), for example once in a branch and again after it, or once in a loop body. Call it once on each path.

### SC305E: `finally()` on something that is not a local

`finally()` ends a local variable declared in the body that calls it. A parameter, `self`, a field, a global, a static, or a local of an enclosing function seen from a closure is destroyed by its owner (`finally() has no effect on 'p'; it is a parameter, which the caller destroys`). Move the value into a local first. With a trivially destroyed local the call is accepted and does nothing (SC305W, `finally() has no effect on 'n'; its type 'i32' is trivially destroyed`).

### SC320E: overloads a generic's bounds do not decide

`call to 'say' cannot be resolved in this generic body: ...`. Overloads that differ only in their `requires` clauses are chosen from the generic's bounds where the call is written. Each note names the bound that selects a candidate, or says none can (a negated conformance, a value predicate).

### SC330E: a function specialization that matches no primary

`fn <> name<Args>(...)` replaces the body of one generic function for those arguments. It is an error when no generic `name` is in scope, when the arguments do not fill every generic parameter, when the signature is not the primary's with the arguments substituted (parameter types and modes, return type, qualifiers), or when more than one primary matches. The note points at the primary and names the part that differs.

### SC331E: a primitive type's name cannot name a declaration

`var u8 = 1` is an error: `u8` always denotes the type, so the variable could never be read. Choose another name; a name containing `#`, such as `#u8`, is a plain identifier.

### SC310W: `&x` converted to a pointer to const

`'&' makes a '*T' where a '*const T' is expected; write 'const &' to take a pointer to const`. The fix-it inserts `const `. Not reported for the `&` marker of an `@inout` argument, for `const &x` or `unsafe &x`, for a pointer held in a variable, inside macro bodies, or in library code. On by default; `-A SC310W` silences it.

### SC333E: two method specializations both apply

A specialization for every instance (`extend <T> G<T> { fn <> m<i32>... }`) and one for an instance (`extend G<u8> { fn <U> m... }`) both apply to a call, and neither fixes both arguments. Specialize the combination in an extension of the instance (`extend G<u8> { fn <> m<i32>... }`).

### SC332E: an interface is not a type

An interface is a set of requirements with no values of its own. A pointer to an interface not declared `virtual` is this error too. It cannot be the type of a variable, parameter, field or return value, an element or generic argument, or the operand of `sizeof` / `alignof`. Bound a generic parameter with it (`fn <T impl Shape> f(x: T)`).

### SC162E: a declared `impl` does not hold

`'Sq' declares 'impl Shape' but does not conform to it: it has no 'name' with the requirement's signature`. Reported at the `impl` clause of a class, struct or union, or of an `extend X impl I`, with a note at each missing requirement in the interface and a fix-it that inserts a stub for each missing method. It is `SC161E` when only associated types are missing. A generic type is checked only for what no type argument can change. See [Declared `impl` is checked at its clause](https://www.kairolang.org/docs/language/interfaces/#declared-impl-is-checked-at-its-clause).

### SC162E: an unmarked member does not satisfy an interface

`'Bump' does not conform to 'Allocator': its 'alloc' is not public`. A member with no visibility written is not public, so it does not make its type conform. Write `pub` on the member. The same code reports `cannot choose an overload here: 'Cfg' has a 'copy' that would implement 'CopiesItself', but it is not public`, with a fix-it adding `pub`.

### SC364E: an allocation attribute with an operand it cannot take

`@create` and `@try_create` take a construction, `@create T(args)` or `@create T { field: value }`; `@alloc` takes a type and constructs nothing; `@destroy` takes one pointer. Each applies to the one unary expression after it, so a member of the new object is reached through parentheses: `(@create T(args))->member`, which the fix-it writes. `@create Config(8080).port`, `@create 3`, `@alloc Config(8080)`, `@destroy(a) b` and `@create [T](...)` (a type that is not a name; give it a `type` alias) are this error.

An allocation attribute also takes no generic arguments: `'@create' takes no generic arguments` / `'@destroy' takes no generic arguments`. `@create<T>(args)` is written `@create T(args)` (the fix-it); `@destroy<T>(p)` is written `@destroy(p)` or `@destroy p` (the fix-it removes the arguments), since `@destroy` infers the type from the pointer. See [`@create` and `@destroy`](https://www.kairolang.org/docs/language/attributes-builtin/#create-and-destroy).

### SC365E: an allocation attribute given arguments it does not take

The allocation attributes take keyword arguments only, each form a fixed set: `count:`, `size:`, `new_size:`, `align:`, and `in: A` on every form. A missing, unknown or repeated keyword, a positional argument (`@create(Arena) T()`: write `in: Arena`), a combination no form has (`@alloc(size: 64)` needs `align:`) and an `in:` that is not a type are this error. See [the allocation attributes](https://www.kairolang.org/docs/language/attributes-builtin/#the-allocation-attributes).

### SC366E: `@set_scoped_allocator` written where it does not apply

The attribute takes one type argument and goes on a function with a body, a block, a class or a struct. It is this error with no argument, several, a keyword argument or an argument that is not a type; on a function with no body (a declaration, `= default`, an interface requirement, an `ffi` function); on a function or method with an expression body and no written return type; on an `extend` (the fix-it removes it; put it on the type); twice on one class or struct; and on a class or struct in a build with no allocation module (`--no-prelude`). See [`@set_scoped_allocator`](https://www.kairolang.org/docs/language/attributes-builtin/#set_scoped_allocator).

### SC367E: a scoped allocator open across a `yield`

A scope stays in effect for everything the thread runs until it closes, and scopes close in reverse order. A generator that yields inside a `@set_scoped_allocator` function or block, or a generator method of a class or struct with the attribute, would hand control back with its scope open. Open the scope on a block with no `yield`, or write the generator as a free function that takes the object. A generator declared inside a scoped function is not inside the scope.

### SC368E: a value that owns memory leaves its allocator scope or arena

A string, a container, or any value whose destructor frees memory holds blocks from the allocator in effect where it was built: inside a `@set_scoped_allocator(A)` function or block that is the scope, and inside a method of a `@set_scoped_allocator(A)` class or struct it is the object's arena. These are errors:

- returning or raising such a value while a scope or an arena is open;
- storing it where it outlives the scope: a static, a variable declared before the scope opened, or a place reached through a parameter (in a method of an arena class, a field of `self` may take it);
- outside the methods of an arena class: calling a non-`const` method on a field that owns memory, assigning to it, writing an element of it, or moving it or a part of it out;
- inside an allocator scope, changing a value that owns memory and outlives the scope: a non-`const` method call, an element store, a compound assignment or an `@inout` argument.

A use of an arena class's field from outside its methods is allowed when the innermost scope serves the class's allocator and the object dies inside that scope; a move out of the field is still an error.

**Fix:** grow the value before the scope opens or after it closes, keep it inside the object, or `.copy()` it.

### SC369E: a function that cannot be exported with a C name

`generic function 'f' cannot be exported: ...` / `parameter 's' of 'greet' has type 'string', which is not a C type` / `'f' returns '[i32]', which is not a C type` / `parameter 'x' of 'f' is passed @inout, as a C++ reference, which C has no type for; take a pointer instead`. An [`@export("name")`](https://www.kairolang.org/docs/language/attributes-builtin/#export) function is also a C function, so it cannot be generic, `eval` or `async`, or able to panic, and every parameter and its result must be a C type passed by value: `bool`, an integer of at most 64 bits, `f32`, `f64`, a pointer, an `unsafe fn` pointer or a plain enum. A note points at the attribute.

### SC370E: two functions define one C symbol

`'render' is already the C name of 'render_table'; two functions cannot define one C symbol`. Two `@export` attributes in one file give the same name, or one gives the name of an `ffi "c"` function the file defines. A note points at the first. The same name exported from two files is a duplicate symbol at the link.

### SC371E: a field of a record with no constructor has no default

`'Flag' declares no constructor, so field 'on' needs a default, and 'bool' has no zero state: a default would have to guess true or false`. A struct or class that declares no constructor is built by its implicit default constructor or by braces, and either way a field with no initializer starts from its type's default. A field of `bool`, an enum with payloads, a record without a default constructor, or an array of these is an error at the record, once per field, with a note at the field. Using the record is not a second error. A `const` field and a field whose type is a generic parameter are not this error.

**Fix:** give the field an initializer (the fix-it writes `= false` for a `bool`), or, in a class, declare a constructor that sets it. See [Default Initialization](https://www.kairolang.org/docs/language/variables/#default-initialization).

### SC372E: an allocation count that is not an integer

`the count of '@cxx::new [T; n]' is an integer, not 'f64'`. The count of `@cxx::new [T; n]` is a number of elements, so it must be an integer.

**Fix:** convert a computed value with `as usize`.

### SC373E: a move out through a pointer or a reference

`cannot move a value of type 'Tok' out of 'p->a': it is reached through a pointer or a reference`. A value reached through a pointer or a reference (`p->f`, `*p`, `p[i]`) belongs to the object it is part of, and moving it out would leave that object moved-from for every other reader. Notes name the transfer and the borrow that avoids it.

**Fix:** copy it (`p->a.copy()`), borrow it (`var *a = &p->a`, the fix-it), or hand it off with `std::move(...)`. See [Moving out through a pointer or reference](https://www.kairolang.org/docs/language/moves/#moving-out-through-a-pointer-or-reference-sc373e).

### SC374E: `override` on a method no base declares `virtual`

`'g' is marked 'override' but overrides nothing: no base of 'Derived' declares a 'virtual' method 'g' taking 0 parameters`. `override` needs a base method of the same name and number of parameters, declared `virtual`.

**Fix:** match the base method's name and parameters, mark the base method `virtual`, or drop `override`.

### SC375E: `virtual` or `override` on a function that cannot be virtual

`'h' cannot be 'virtual': a function that is not a method is never virtual and overrides nothing` / `'g' cannot be 'virtual': a method declared in an extension is never virtual and overrides nothing`. Only a method in a class's own body takes a dispatch slot.

**Fix:** remove the keyword, or move the method into the class.

### SC376E: a constructor declared in an extension

`a constructor of 'S' cannot be declared in an extension; an extension adds no constructors`.

**Fix:** declare the constructor in the record, or write a static method that builds the value. See [Extends](https://www.kairolang.org/docs/language/extends/).

### SC378E: a special member named as a value

`'copy' on a 'i32' is its copy constructor, which is not a value; call it, as 'x.copy()'` / `the destructor is called as 'x.finally()'; it is not a value`.

**Fix:** call it with `()`.

### SC379E: an argument borrows a value that a later argument moves

`'f' is borrowed by this argument and moved by a later argument of the same call, so the call reads a moved-from value`. A note points at the move. See [Borrowed and moved by the same call](https://www.kairolang.org/docs/language/moves/#borrowed-and-moved-by-the-same-call).

**Fix:** pass `f.copy()` to the moving parameter, or move into a local first.

### SC380E: an operator in an extension of a nullable type

`an extension of a nullable type cannot declare an operator yet; write a method, or extend the non-nullable type`. A binary operator on the nullable of a record is the one allowed form.

### SC381E: an allocation function called by name

`'create' is not called by name; write '@create T(args)'`. `create`, `try_create`, `alloc` and their `_in` and slice forms are used through their attribute form, and the message names it. See [the allocation attributes](https://www.kairolang.org/docs/language/attributes-builtin/#the-allocation-attributes).

### SC382E: `finally()` called with arguments

`'finally()' takes no arguments`.

**Fix:** call `x.finally()`.

### SC383E: a range in a generic body with no element type

`this range has no element type: a bound is typed only per instance and the other bound has no type of its own`. A note points at the bound that only the instance types.

**Fix:** give a bound a concrete type, or declare the range's type.

### SC384E: an operator that a nullable and its payload type both declare

`'op +' on 'Both?' is ambiguous: 'Both?' declares it, and 'Both' has one too; which one a nullable operand calls is not decided yet`. Notes point at both declarations.

**Fix:** call the one you mean as a method, or unwrap the operands.

### SC385E: declaration type inference nested too deep

`inferring the type of 'v12' exceeded the nested scope limit (12)`.

**Fix:** write a type somewhere in the chain, or raise the limit with `--cmax-scope-depth`.

### SC386E: a binder form that a loop over a dependent range cannot take

`a loop over a C++ range that depends on a type parameter binds a name, '*name' or '_' (no type, no '?', '*' only on a single binder)` / `a loop over a range whose bound only the instance can type binds one name or '_' (no type, no '*' or '?')`. In a generic body the element type of such a range is the instance's, so a typed binder, a `?` binder or several binders are errors.

### SC387E: a mutable pointer binder over a stored generator value

`'for *x' over the generator value 'g' points to const: the loop cannot see what it yields, so a write through 'x' could be lost; write 'for const *x'`.

**Fix:** use `for const *x`, or loop over the generator call directly.

### SC005W: a name reserved for C++ interop

Kairo names reach C++ unchanged (in `--emit-headers` headers and through `#include "file.k"`), so a name C++ reserves is warned. `__x` and `_Upper` warn on every name, fields, parameters and locals included. A plain leading underscore (`_count`) warns only on a declaration C++ code can name: a `pub` one, or an unmarked or `prot` one in a file under a `module.k`. `priv` declarations, parameters and locals do not warn.

## Naming Conventions

### SC388W: a name that does not follow the naming convention

Message: `constant 'max_size' is not UPPER_SNAKE_CASE; the convention is 'MAX_SIZE'`. The first word names the kind (`variable`, `parameter`, `field`, `function`, `constant`, `struct`, `generic parameter`, ...) and the message names the conforming spelling when there is one. The conventions are in [Naming Conventions](https://www.kairolang.org/docs/language/variables/#naming-conventions): variables, parameters, fields, pattern bindings, functions and methods are snake_case; constants (a file-scope `const`, an `eval` binding, a generic value parameter) are UPPER_SNAKE_CASE; types and generic type parameters are PascalCase.

```kairo
const max_size = 64           // warning SC388W
struct http_server { }        // warning SC388W
fn GetName() -> string { return "" }   // warning SC388W
```

Leading and trailing `_`, the `#` escape and digits are not part of the test. Not checked: constructors, operators, `main`, enum variants, modules, overrides, names C or C++ spells (`ffi`, imported, `@export`), names a macro expansion makes, and library code.

**Fix:** the fix-its rename the declaration and every name in the same file bound to it (uses, calls, member accesses, type names, named arguments, initializer fields, other declarations of it, the constructors of a renamed type). Uses in other files are not edited. No fix-it is offered when the rename could break the file: a use a macro expansion makes, a same-spelled name nothing is bound to (a use in a generic body), or the new spelling already naming something else. To keep a name, put `@no_warn(SC388W)` on its declaration, or pass `-A SC388`.

---

## Characters and String Literals

### S011E: a character that cannot appear in source

`NUL byte in source; a source file is text and cannot contain U+0000` / `character U+1F600 cannot appear in an identifier, or anywhere outside a string, a character literal or a comment` / `character U+0301 cannot start an identifier` / `character '$' cannot appear outside a string, a character literal or a comment`. A NUL byte is an error anywhere in a file, in a string or comment too. A non-ASCII character outside a string, character literal or comment must be `XID_Start` / `XID_Continue` (part of a name) or `White_Space`. `$`, a backtick, `\` outside a literal and DEL are not part of any token: a run of them is reported once, where it reaches code; inside a macro argument that is stringified or dropped it is not an error. See [Identifiers](https://www.kairolang.org/docs/language/variables/#identifiers).

### S022W: `\{` or `\}` outside an f-string

The escape is the brace and the literal is kept; the fix-it removes the backslash.

### S025W: an octal escape outside a byte string

`octal escape '\033' outside a byte string; write '\x1b' (octal escapes are for byte strings, b"...")`. The fix-it writes the hex escape.

### S097E: malformed byte string

One of: a non-ASCII character in `b"..."`; `br` / `rb` (no raw byte string); `bf` / `fb` (no interpolation); a suffix; a byte string joined with a string. `\u` / `\U` in a byte string is S029E, `\b` is S032E. See [Byte strings](https://www.kairolang.org/docs/language/primitives/#byte-strings).


### S104E: a base prefix with no digits

`'0x' must be followed by at least one base-16 digit`. `0x`, `0b` and `0o` need at least one digit of their base.

**Fix:** write the digits.

### S105E: a character literal that does not hold one character

`empty character literal` / `character literal holds 2 characters; it must hold exactly one`. A character literal holds exactly one character. The fix-it offers a string literal when the literal is plain.

### S064E: a prefixed string as an ffi language or header path

`the language of 'ffi' is a plain string; remove the 'r' prefix` / `an ffi header path is a plain or raw string; remove the 'b' prefix`. The language string takes no prefix; the header path is a plain or a raw string, never `f` or `b`. The fix-it removes the prefix, except when the prefix keeps a letter the path takes (`rf`). See [FFI Header Imports](https://www.kairolang.org/docs/language/imports/#ffi-header-imports).

### S060E: a prefixed string as the language of `inline`

`the language of 'inline' is a plain string; remove the 'r' prefix`. The fix-it removes the prefix.

## Portability

### P003E: a primitive type is not available on the target

`f80` exists only where the target ABI's `long double` is x87 extended precision. The error names the target and what its `long double` is.

**Fix:** use `f64` where `long double` is binary64, or `f128` where it is binary128. See [Primitives](https://www.kairolang.org/docs/language/primitives/#f80-follows-the-targets-long-double).

### P011E: a target Kairo programs cannot be built for

`target 'wasm32-unknown-unknown' is not supported: a WebAssembly target with no operating system has no C library, which Kairo's runtime needs`, with a note naming `--target=wasm32-wasi`. Any WebAssembly triple with no operating system is refused this way (`wasm32`, `wasm32-unknown-none`, `wasm64-unknown-unknown`), with or without `--freestanding`, when Kairo code is compiled or linked: a `.k` input, a C++ input that includes a `.k`, or an object that carries Kairo code. A plain C or C++ build for such a target (with `kcc`, or `kairo` given only C/C++ inputs) is not refused. A `wasm32-wasi` module also runs in a browser: see [Kairo in the browser](https://www.kairolang.org/docs/toolchain/kairo/#kairo-in-the-browser).

### P007E: bundled sysroot for the target is malformed

A `--target` matched a folder under `<prefix>/sysroot/`, but the folder is not a directory, has no `SYSROOT.toml`, the manifest does not parse, or its `llvm_version` is of another major than the compiler's LLVM. A note says which.

**Fix:** restore the manifest by re-extracting the sysroot, rebuild a sysroot made for another LLVM with `ksys build <target> --out <dir>`, or remove the folder to fall back to `--sysroot`. See [Cross-compilation](https://www.kairolang.org/docs/language/c-cpp-toolchain/#cross-compilation).

---

## Value Arms

The value forms of `if`, `match`, and `try`. See [Control Flow](https://www.kairolang.org/docs/language/control-flow/#if-as-an-expression-ternary-equivalent).

### S073E: braced value arm in an 'if', 'try' or 'match' expression

Messages:

- `value arms are written '=> expr'; '{ }' arms are statement-only`
- `an arm is a single expression, not a block; use a statement expression '({ ... })'`
- `a statement arm takes no '=>': write the block alone`
- `a value arm takes no braces: write the value after '=>'`

#### value arms are written '=> expr'

the expression forms of `if`, `try` and `match` give each arm its value with `=>`. a `{ }` after a control keyword is always a statement block, so braces cannot hold an arm's value. `=>` introduces exactly one value expression.

##### example

```kairo
var z = if a == b { 2 } else { 0 }                  // error
var n = try { parse(s) } catch { 0 }                // error
var k = match s { case 2 { x + y } default { 0 } }  // error
```

##### how to fix

replace each `{` with `=>` and drop its `}`; the fix-it does this when the braces hold a single expression:

```kairo
var z = if a == b => 2 else => 0
var n = try parse(s) catch => 0
var k = match s {
    case 2 => x + y
    default => 0
}
```

an arm that needs several statements belongs in the statement form (`if c { ... }`, a statement-form `match`), or in a `({ ... })` statement expression. to `try` a brace expression such as a set literal, parenthesize it: `try ({1, 2}) catch => {}`.

##### '=>' followed by braces

an arm is one form or the other, never both. `=>` and braces together is how an arm is written in languages whose arms are blocks:

```kairo
match x {
    case 1 => { e }           // error: a value arm takes no braces
    case 2 => { x(); y(); }   // error: a statement arm takes no '=>'
}
```

```kairo
match x {
    case 1 => e               // value form: the arm yields e
    case 2 { x(); y(); }      // statement form: the arm yields nothing
}
```

the fix-it drops the braces around a single expression and drops the `=>` in front of statements. a one-element set literal as an arm's value takes a trailing comma: `=> { e, }`.

### S073E: `unsafe { e }` in an expression

`'unsafe { e }' in an expression is a set literal; the expression form is 'unsafe (e)'`. In expression position the braces after `unsafe` hold one element of a set literal, not a block. The fix-it rewrites the braces to parentheses:

```kairo
var a = unsafe { 1 + 2 }   // error
var b = unsafe (1 + 2)     // ok
```

A set with two elements or a trailing comma (`unsafe { 1, 2 }`, `unsafe { 3, }`) stays a set, and the statement block `unsafe { a = 5 }` is unchanged.

### S074E: expected '=>' before a value arm

Messages:

- `expected '=>' after condition`
- `expected '=>' after 'else'`
- `expected '=>' after pattern`
- `expected '=>' after catch arm`

#### expected '=>'

in the expression forms of `if`, `try` and `match`, the condition, the `else`, the case pattern and the catch arm are each followed by `=>` and then the arm's value.

##### example

```kairo
var z = if c 1 else => 2      // missing '=>' after the condition
var z = if c => 1 else 2      // missing '=>' after 'else'
```

##### how to fix

insert `=>` where the fix-it points: `var z = if c => 1 else => 2`.

### S075E: match arms mix '=>' and '{ }' forms

Messages:

- `match arms mix '=>' and '{ }' forms`

#### match arms mix '=>' and '{ }' forms

a `match` in statement position is either a statement (every arm is a `{ }` block) or a value (every arm is `=> expr`). an arm of each kind in one `match` is neither.

##### example

```kairo
match s {
    case 1 { f() }
    default => g()     // the other arms are blocks
}
```

##### how to fix

pick one form for every arm: `default { g() }` for a statement match, or `case 1 => f()` for a value match.

### S076E: match arms separated by a comma

Messages:

- `match arms are not separated by ','`

#### match arms are not separated by ','

the arms of a `match` follow each other directly; a value arm ends where its expression does. a `,` after an arm (the Rust spelling) is not part of the grammar.

##### example

```kairo
var k = match s {
    case 1 => a,       // error
    default => b
}
```

##### how to fix

delete the comma.

### S077E: nested 'if' or 'try' expression must be parenthesized

Messages:

- `an 'if' expression here must be parenthesized`
- `a 'try' expression here must be parenthesized`

#### nested 'if' or 'try' expression must be parenthesized

the last arm of an `if` or `try` expression runs to the end of the surrounding expression. where such an expression sits in front of more of the enclosing construct, it is ambiguous to the reader which construct the following `else`, `=>` or `catch` belongs to, so it must be parenthesized. the positions are:

- the `then` arm, or an `else if` arm, of an `if` expression
- the condition of an `if` or `else if`
- a [`where` guard](https://www.kairolang.org/docs/language/pattern-matching/#where-guards)
- the operand of a `try` expression, or any catch arm except the last
- a `match` scrutinee

##### example

```kairo
var z = if a => if b => 1 else => 2 else => 3      // error
var n = try try f() catch => 1 catch => 2          // error
```

##### how to fix

parenthesize the inner expression:

```kairo
var z = if a => (if b => 1 else => 2) else => 3
var n = try (try f() catch => 1) catch => 2
```

an inner `try` takes every `catch` that follows it, so in `try try f() ...` the outer `try` is left without arms and the intended split cannot be recovered; no fix-it is offered there. parenthesize the inner `try` together with its own arms.

an `if` or `try` needs no parentheses as the final `else` arm, the final catch arm, a match arm value, a whole initializer, a call argument or a return value.

### S078W: 'if' or 'try' expression as an operator's operand

Messages:

- `this 'if' expression extends to the end of the expression`
- `this 'try' expression extends to the end of the expression`

#### this 'if'/'try' expression extends to the end of the expression

the last arm of an `if` or `try` expression takes everything up to the end of the surrounding expression. as the right operand of a binary operator, or the operand of a prefix operator, that is easy to misread:

```kairo
var z = x + if c => 1 else => 2 + 5     // x + (if c => 1 else => (2 + 5))
```

the parse is well-defined; the warning is only about readability. assignment operators and variable initializers are exempt, since their right side runs to the end of the expression anyway.

##### how to fix

parenthesize the `if` or `try`: `x + (if c => 1 else => 2) + 5`.

### S079W: '=>' between 'else' and 'if' is redundant

Messages:

- `write 'else if'`

#### write 'else if'

`else => if c => a else => b` and `else if c => a else => b` parse to the same thing, an `if` expression whose final arm is another `if`. only `else if` is idiomatic.

##### how to fix

delete the `=>`; the fix-it does this. to keep a nested `if` as the final arm on purpose, parenthesize it: `else => (if c => a else => b)`.

## Calling Conventions

The rules these enforce are in [Calling conventions](https://www.kairolang.org/docs/language/functions-declarations/#calling-conventions). A forward declaration or out-of-line definition whose convention differs from the other declaration is R039E (redeclared with a different qualifier), with the convention named in the error and the note.

### SC133E: two calling conventions on one function

```
'@preserve_most' and '@preserve_all' cannot both be on one function; a function has one calling convention
```

```kairo
@preserve_most @preserve_all     // error SC133E
priv fn slow_path(n: usize) { }
```

**Fix:** keep one: `@preserve_all` when callers keep floating-point or vector values live across the call, `@preserve_most` when they keep only integers. The fix-it removes the second.

### SC134E: a calling convention on a function that cannot have one

```
a calling convention cannot be set on {kind}
```

`{kind}` is a constructor, a destructor, an operator, `'main'`, a generator, an `'async'` function, a closure or an `'eval fn'`. Code Kairo does not write calls each of these (object lifetime, the C runtime, coroutine support, closure calls, the constant evaluator), and it always calls with the C convention.

```kairo
priv class Buffer {
    @preserve_most          // error SC134E: a constructor
    fn Buffer(self) { }
}
```

**Fix:** move the slow work into a `priv` free function that carries the convention, and call it from here.

### SC135E: an override disagrees with the convention of the method it overrides

```
'{m}' has {convention}, but the method it overrides has {convention}
```

A call through a base reference uses the base method's convention, whichever override it reaches, so every method of one override set needs the same convention (or none). The rule covers a method that overrides a base virtual without the keyword.

```kairo
priv class Base {
    @preserve_most virtual fn tick(self) { }
}
priv class Derived derives Base {
    override fn tick(self) { }     // error SC135E
}
```

**Fix:** write the same convention on every method of the set, or on none.

### SC136E: a calling convention cannot cross the C/C++ boundary

```
'@preserve_most' cannot cross the C/C++ boundary: GCC cannot call it
```

GCC has no spelling for these conventions. An `ffi "c"` / `ffi "c++"` declaration, or any function that is not `priv`, written or by default (an unmarked function is `priv` when no `module.k` is above its file, and `prot` under one), is in the module's emitted C++ header and its `#include "x.k"` interface, where code GCC compiled could call it.

```kairo
@preserve_most
pub fn grow(n: usize) { }        // error SC136E: not priv

@preserve_most
priv fn grow_slow(n: usize) { }  // fine
```

**Fix:** make the function `priv`, or give the public entry point the default convention and have it call a `priv` function that carries one.

### SC137E: the calling convention is not available on the target

```
'@preserve_most' is not available on {triple}
```

LLVM implements the three conventions on x86-64 and AArch64 only (any operating system). Elsewhere the attribute would be dropped with a warning and the call would use the C convention, so Kairo makes it an error.

**Fix:** remove the attribute, or keep the declaration that carries it in code built only for x86-64 and AArch64.

---

## Assumptions, member types, overrides and `in`

### SC362W: an unchecked assumption outside `unsafe`

`'@assume' is unchecked at this optimization level: a false condition is undefined behavior; wrap it in 'unsafe' to acknowledge`, and the same for `'__builtin_unreachable'` (`reaching it is undefined behavior`). From `-O1` the assert that tests the condition at `-O0` is stripped, so a false condition is undefined behavior. The warning appears at `-O1` and above only, and not inside `unsafe`:

```kairo
fn f(n: i32) -> i32 {
    @assume(n > 0)             // warning at -O1 and above
    unsafe { @assume(n > 1) }  // no warning
    return n
}
```

### R021E: a base's member type written bare in a derived class

`'Inner' is not a member of 'D'; 'B::Inner' is`. A member type of a base is named through a qualified path in a derived class, never by its bare name. The fix-it inserts the qualifier:

```kairo
class B {
    pub class Inner { pub var v: i32 = 0 }
}

class D derives B {
    pub var i: Inner = Inner()                   // error
    pub var j: B::Inner = B::Inner()             // ok
    pub var k: Self::Inner = Self::Inner()       // ok
}
```

### SC150E: an `override` that overrides nothing

`'f' is marked 'override' but overrides nothing: one of its parameters is passed differently from the base method's; an override keeps the base's parameter passing`. A note at the base method says how the two forms differ: a `const x: T` parameter is passed by reference and `x: T` by value. An override repeats the base method's passing:

```kairo
class Base {
    virtual fn f(self, s: string) -> i32 { return 1 }
}

class D derives Base {
    override fn f(self, const s: string) -> i32 { return 7 }   // error: the base takes 's' by value
}
```

### SC066E: `in` without an `op in`

`'in' needs an 'op in' on 'Plain' taking a 'i32'`. `x in y` calls the `op in` of `y`'s type that takes `x`. A type with none is rejected where the expression is written, in a generic class too: `v in self` in a method of `class <T> Bag` with no `op in` is SC066E at the definition, not at an instantiation.

### SC182E: a value that cannot be copied or moved out

<a id="sc182e-an-if-arm-that-cannot-be-moved-or-copied"></a>

A value is transferred by value (into a variable, a by-value parameter, a `return`, a container, the result of an expression), the transfer cannot move it, and its type cannot be copied. The message says which: `cannot copy a value of type 'File': it declares a move constructor and no copy constructor`. A move out of a place reached through a pointer or a reference is [SC373E](#sc373e-a-move-out-through-a-pointer-or-a-reference). A note says why the value cannot be moved. The cases:

- **A `const` value.** A `const` local or parameter is never moved from, so passing one by value copies it.
- **A borrowing binder.** A `for` or `case` binder over an element that cannot be copied borrows it, so passing it by value copies it. Moving a `case` binder out of a `match` over a value the match does not own (a `const` parameter, a pointer's target) is the same error.
- **A copying binder.** `case var v` and a plain binder in a binder list (`for (k, v) in m`, `var (a, *b) = t`) copy their part. The fix-it binds it in place: `case const v`, or `const *v` over a pointer part. Over a loop whose `op in` yields the element read-only (a `const` vector, a set, a type with only `op in (const self)`), the note suggests `const *x`.
- **An `if` arm or a `??` operand.** An arm, or either side of `x ?? y`, that names a field, an element, a `const` parameter or a pointer's target is copied into the result. A local or a by-value parameter there moves.
- **A copy the type does not allow.** A deleted copy constructor (the note points at it); a copy constructor whose requirements fail for this type (`copying it copies each 'T', and 'T' cannot be copied`); the derived `a + b` of a type that cannot be copied, which copies `a` (write `a += b`).
- **Collection literals.** A vector, set or map literal copies its elements out of the literal, so a literal of elements that cannot be copied is SC182E unless it is the whole initializer of a `var` of the collection type. A `const` element is never copied implicitly: write `x.copy()`.
- **Generic instances.** A transfer out of a `const` place or a pack element copies, and an instance whose type cannot be copied is SC182E at the instantiation, with a note at the copy.
- **A C++ body's copy.** A value passed to a C++ `const T&` whose template body copies it (`v.push_back(s)` with a `const` string) is SC182E at the argument when the program is built, with a note at the C++ function. Type checking alone does not report it.

Fix it by borrowing the value (`const`, `*x`, `&x`), by copying it explicitly (`x.copy()`, where the type has a `copy` method), or by moving from a local that owns it.

---

## Driver and Command Line

### I958F: no clang backend available

`cannot compile the runtime: no clang backend` / `cannot compile C/C++ sources: no clang backend`. The driver needs the bundled clang backend to compile the runtime or C and C++ sources, and none is available. The backend ships in the toolchain tree beside the `kairo` binary, and a binary copied out of that tree has nothing to load it from.

**Fix:** run `kairo` from the installed toolchain tree, or reinstall it. A relocated tree keeps its `bin` and `lib` directories together.

### I959F: `-o` names one output but the build produces several

`-o {file} names one output, but this build emits {n}` / `-o {file} names one output, but this build preprocesses {n} inputs`. `-o` names a single file, and the build writes more than one: several inputs preprocessed, several `--emit` kinds, or several inputs compiled with `-c`.

**Fix:** drop `-o`, build one input at a time, or use `--cache-dir <dir>`.

### I960F: `-o` names a directory

`-o {path} is a directory; -o names the output file, and object files go to --cache-dir <dir>`. The path is a directory or ends in `/`.

**Fix:** give a file path such as `-o build/main`.

### I961F: `--emit` names no output to write

The selected `--emit` mode produces no file.

**Fix:** pick a mode that emits output, or drop `--emit`.

### U027E: `--init` could not create the project

The argument is bad, the target path already exists, a template could not be read, or a file could not be written. The message names which.

**Fix:** correct what the message names and run the command again.

### U028E: a required command-line argument is missing

No input files were given, or a flag the command requires was not passed.

**Fix:** give the missing input file or flag.

### U029E: no command-line arguments were provided to the parser

The command-line parser was called with an empty argument vector.

### U030E: `--incr-verify` found an unsound dependency record

`incremental verification found an unsound dependency record`. `--incr-verify` found recorded dependency rows that leave out a module a full run changes, or a recorded hit whose result differs from the full run.

**Fix:** clear the incremental cache and run again.

### U003E: a flag given an invalid value

A well-formed flag with a value it cannot take: a bad boolean, enum, integer or float, a value on a flag that takes none, an unknown `--emit` or `--emit-scope` value, an `--emit` value that is not implemented, a `--disable-kairo-pass` naming a pass that does not exist, or a `--progress` value outside `auto`, `always`, `never`, `lines`.

### U023F: an output file could not be written

Every output file written on request (statistics, time trace, import use, interface and dependency dumps, `--emit-ast-bin`) reports a failed write as U023. The fatal form is a failed `--emit-ast-bin` write.

---

## See also

- [Panic](https://www.kairolang.org/docs/language/panic/)
- [Collections](https://www.kairolang.org/docs/language/collections/)
- [Function Overloading](https://www.kairolang.org/docs/language/functions-overloading/)
- [Default Parameters](https://www.kairolang.org/docs/language/functions-parameters/#default-parameters)
- [Class Lifecycle](https://www.kairolang.org/docs/language/classes-lifecycle/)
- [Plain Enums](https://www.kairolang.org/docs/language/enums-plain/)
- [Generators](https://www.kairolang.org/docs/language/functions-generators/)
- [Pattern Matching](https://www.kairolang.org/docs/language/pattern-matching/)
