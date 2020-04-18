
<details>
  <summary>DISCLAIMER!</summary>

Unofficial, work in progress! This is still a stub. Please help extending it.
There may be inaccuracies in this guide. 
The guide assumes some intermediate knowledge. 


The general tutorials can be found here:  
http://nim-lang.org/docs/tut1.html  
http://nim-lang.org/docs/tut2.html


The manual provides an overview of the language:
http://nim-lang.org/docs/manual.html  

</details>


## Comparison

Feature | Java | Nim
---|---|---
Compilation | JVM bytecode | C/C++/Obj-C/JS source
Paradigms | class-based, object-oriented | procedural, compile-time
Metaprogramming | reflection, annotations | macros, templates, generics
Memory management | Garbage collected | [Multiple strategies: garbage collected, manual, automatic](https://nim-lang.org/docs/gc.html)
Blocks | Uses curly braces | Uses indents like Python, another option is [statement list expression](https://nim-lang.org/docs/manual.html#statements-and-expressions-statement-list-expression)
Operators | Predefined set of symbols, `1+-1` easily parsed as `1 + (-1)`, no overloading | Custom operators, overloading, subscripts, curly subscripts `a{b}`, experimental [call and dot operators](https://nim-lang.org/docs/manual_experimental.html#special-operators), [first character based precedence](https://nim-lang.org/docs/manual.html#syntax-precedence), strong spaces when using [command call syntax](https://nim-lang.org/docs/manual.html#procedures-command-invocation-syntax) and prefix operators
Ternary operator | `a ? b : c` | `if a: b else: c`
Switch/case expression | `switch (a) { case b -> c }` | `case a<newline>of b: c`
Return statements | `return x;` | [Multiple options](https://nim-lang.org/docs/manual.html#statements-and-expressions-return-statement): implicit return at the end of a proc, result variable, explicit return statement
Discarding method return values | `foo();` is a valid statement if `foo()` returns a value | `foo()` is not a valid statement if `foo()` returns a value, you have to use the [`discard` statement](https://nim-lang.org/docs/manual.html#statements-and-expressions-discard-statement).
Procedures/methods | Defined in classes, static methods are qualified like `Class.staticMethod(arg1, arg2)`, instance methods are called like `obj.method(arg1, arg2)`. Instance methods are polymorphic on the instance. | Defined in modules, order of declaration is important, [forward declaration](https://nim-lang.org/docs/manual.html#procedures) is sometimes needed. [UFCS](https://nim-lang.org/docs/manual.html#procedures-method-call-syntax): `foo(a)` is the same as `a.foo()` and even `a.foo`. [Multimethods](https://nim-lang.org/docs/manual.html#multiminusmethods) are optional and polymorphic on all arguments.
Number types | Signed integers of 8, 16, 32 and 64 bits (8 and 16 bits are actually 32 bits in bytecode), floats of 32 and 64 bits | Unsigned and signed integers with bitsize in type name e.g. `int32`, `int` has platform-dependent size, `float` is always float64, compatibility types like `cint` available and use C defined types.
Boolean type | `boolean`, one of `true` or `false`, 32 bit integer | `bool`, enum of `true` or `false`, 8 bit integer
Char type | `char`, 32-bit integer, treated as unsigned 16-bit integer | `char`, unsigned 8 bit integer, `cchar` and `cuchar`, `cschar` types for compatibilty with C 
Enums | Implemented as ordered singleton instances of a class | 8 or 16 bit enumerations like C, can be used as array indices
Strings | Immutable wrapper around `char[]` | Similar to `seq[char]`, mutable and growable, compatible with `openarray[char]`
String literals | `"str"`, `"""str"""` as of Java 13 | `"str"`, `"""str"""`, `foo"str"` ([raw string literals](https://nim-lang.org/docs/manual.html#lexical-analysis-raw-string-literals))
Collection types | Variable-length arrays in the core language, `List`, `Set`, `Map` interfaces in the standard library | `array[I, T]` where I is a compile time integer or range type, [`UncheckedArray[T]`](https://nim-lang.org/docs/manual.html#types-unchecked-arrays), `seq[T]`, [Pascal-style bitset type `set[T]`](https://nim-lang.org/docs/manual.html#types-set-type), slice type with `a..b`, tuples and named tuples, standard library: [tables](https://nim-lang.org/docs/tables.html), [sets](https://nim-lang.org/docs/sets.html) and [more](https://nim-lang.org/docs/lib.html#pure-libraries-collections)
Collection literals | `new int[] {1, 2, 3}` | array: `[1, 2, 3]`, seq: `@[1, 2, 3]`, bitset: `{1, 2, 3}`, [table constructor](https://nim-lang.org/docs/manual.html#statements-and-expressions-table-constructor)
Typeclasses | Interfaces | Experimental [concepts](https://nim-lang.org/docs/manual_experimental.html#concepts), intersection/union types, [`openarray`](https://nim-lang.org/docs/manual.html#types-open-arrays), [`range`](https://nim-lang.org/docs/manual.html#types-subrange-types)
Generics | Erased and for reference types (subject to change with [Project Valhalla](https://openjdk.java.net/projects/valhalla/), uses angle brackets like C++ | Similar in implementation to C++ templates but uses square brackets like Scala
Variance in generics | `? extends T`/`? super T`, generics invariant by default | `out T`/`in T`, [experimental](https://nim-lang.org/docs/manual_experimental.html#covariance), generics invariant by default
Type aliases | None | `type Foo = Bar`
Type inference | `var` type for locals, diamond operator, [lambda inference](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html#target-typing) | `let`/`const`/`var` don't need type annotation if initialized, routine generics can be inferred from arguments, `auto` return type. No inference for anonymous procs or object constructor generics. Empty seq (`@[]`) needs type annotation