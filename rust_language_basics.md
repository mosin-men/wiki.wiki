# Rust Language Basics

* Uses `use` to include, e.g. `use std::env::args;`
* Anything that ends with an `!` is a macro.

### Flow Control
* `for` loop is purely iterative:
  * `for <element> in <collection> { ... }`
  * `for i in 0..n` stops at n - 1
  * `for i in 0..=n` stops at n
* `while` loop is basically what it is everywhere else
* `loop { ... }` loops endlessly until explicit `break` is encountered
* Loops can be labeled like `'outer: loop { 'inner: loop { ... } }`.
  * Outer loop can be broken with `break 'outer` to break both loops

### Variables
* Declare immutable with `let`
* No type needed, but can be specified:
  * `let x:u32 = 4`
  * `let x = 10u32`
  * `let x = 10 as u32` (can also be used for on-the-fly casting)
  * Rust will try to figure this out as best it can
* Primitives will COPY, structures MOVE

### Structures
* Defined with `struct` keyword
* May be empty
* Must be fully initialized when declared

### Printing
* `println!` does not need type format specifiers, but `{:?}` will print debug output