# Kairo Wiki

This wiki mirrors the language reference from [kairolang.org/docs](https://www.kairolang.org/docs). The canonical docs are on the website; this wiki exists for offline reading, GitHub-native browsing, and link-from-source convenience.

For the compiler, releases, and project status, see the [main repository](https://github.com/kairolang/kairo).

## Language Reference

### Basics
- [[Primitives]]
  - [[Lane-vectors]]
- [[Collections]]
- [[Variables]]
- [[Nullables]]
- [[Operators]]
- [[Value-categories]]
- [[Comments]]

### Statements & expressions
- [[Control-flow]]
- [[Pattern-matching]]
- [[Functions]]
  - [[Functions-parameters]]
  - [[Functions-parameter-modes]]
  - [[Functions-overloading]]
  - [[Functions-generators]]
  - [[Functions-declarations]]
- [[Closures]]

### Types
- [[Type-system]]
  - [[Type-aliases]]
- [[Structures]]
- [[Enums]]
  - [[Enums-plain]]
  - [[Enums-adt]]
- [[Unions]]
- [[Classes]]
  - [[Classes-lifecycle]]
  - [[Classes-inheritance]]
  - [[Classes-out-of-line]]

### Abstraction
- [[Interfaces]]
  - [[Interfaces-requirements]]
- [[Extends]]
- [[Generics]]
- [[Requires]]
- [[Where]]
- [[Operator-overloading]]

### Conversions
- [[Casting]]
  - [[Casting-implicit]]
  - [[Conversion-lattice]]

### Memory & concurrency
- [[Pointers]]
- [[Ownership]]
- [[Moves]]
- [[Tether]]
  - [[Tether-proof-model]]
  - [[Tether-bounds]]
  - [[Tether-promotion]]
  - [[Tether-threading]]
  - [[Tether-internals]]
- [[Allocators]]
- [[Unsafe]]
- [[Concurrency]]

### Errors
- [[Panic]]
- [[Diagnostics]]

### Compile time
- [[Eval]]
- [[Macros]]
  - [[Macros-builtin]]
- [[Attributes]]
  - [[Attributes-builtin]]

### Program structure
- [[Modules]]
- [[Imports]]

### Interop
- [[C-cpp]]
  - [[C-cpp-toolchain]]
  - [[C-cpp-calling]]
  - [[C-cpp-exposing]]
  - [[C-cpp-memory]]
  - [[C-cpp-exceptions]]
  - [[C-cpp-abi]]

## Other resources

- [Issues](https://github.com/kairolang/kairo/issues)
- [Discussions](https://github.com/kairolang/kairo/discussions)
- [Releases](https://github.com/kairolang/kairo/releases)