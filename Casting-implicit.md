
# Implicit Conversions

Some conversions need no `as`. Explicit conversions are covered in [Casting](https://www.kairolang.org/docs/language/casting/).

## Widening

[Integer and float widening](https://www.kairolang.org/docs/language/conversion-lattice/#2-the-rule-set) is implicit; no `as` required:

```kairo
var a: i32 = 42
var b: i64 = a       // implicit
```

`as` is permitted but redundant for widening conversions.

## Upcasting (derived to base)

[Derived-to-base pointer conversion](https://www.kairolang.org/docs/language/classes-inheritance/#inheritance) is implicit; no `as` required:

```kairo
class Animal { ... }
class Dog derives Animal { ... }

var dog = Dog("Rex", "Labrador")
var animal: *Animal = &dog   // implicit upcast
```

Inside a generic body, a pointer to a type parameter bounded `T derives Base` upcasts to `*Base` the same way: the bound proves every argument derives `Base`.

## See also

- [Casting](https://www.kairolang.org/docs/language/casting/)
- [Conversion Lattice](https://www.kairolang.org/docs/language/conversion-lattice/)
- [Type System](https://www.kairolang.org/docs/language/type-system/#implicit-conversions)
- [Primitives](https://www.kairolang.org/docs/language/primitives/)
- [Pointers](https://www.kairolang.org/docs/language/pointers/)
- [Classes: Inheritance](https://www.kairolang.org/docs/language/classes-inheritance/)
- [Implicit `op as`](https://www.kairolang.org/docs/language/operator-overloading/#implicit-op-as)
