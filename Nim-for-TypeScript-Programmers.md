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

Feature              |  TypeScript                          | Nim
---------------------|--------------------------------------|-----------------------------------------
Execution model      | JavaScript code (Compiler)           | JavaScript code (Compiler)
Written using        | TypeScript                           | Nim
License              | Apache                               | MIT
Version (Mayor)      | `3.x`                                | `1.x`
Typing               | Static                               | Static
Meta-programming     | :negative_squared_cross_mark: [#issue-13252](https://github.com/Microsoft/TypeScript/issues/13252#issuecomment-334646630), [Decorators](https://www.typescriptlang.org/docs/handbook/decorators.html) are limited | :heavy_check_mark: template, macro
int8/16/32/64 types  | :negative_squared_cross_mark:        | :heavy_check_mark:
float32/float64 types | :negative_squared_cross_mark:       | :heavy_check_mark:
Char types           | :negative_squared_cross_mark:        | :heavy_check_mark:
Subrange types       | :negative_squared_cross_mark: [#issue-225324972](https://github.com/microsoft/TypeScript/issues/15480#issue-225324972) | :heavy_check_mark:
JSON types           | :negative_squared_cross_mark: [#issue-56296923](https://github.com/microsoft/TypeScript/issues/1897#issue-56296923) | :heavy_check_mark:
Regex types          | :negative_squared_cross_mark: [#issue-128264906](https://github.com/Microsoft/TypeScript/issues/6579#issue-128264906) | :heavy_check_mark:
Option types         | :negative_squared_cross_mark:        | :heavy_check_mark:
Dependent types      | :negative_squared_cross_mark:        | :heavy_check_mark:
Operator Overloading | :negative_squared_cross_mark:        | :heavy_check_mark:
Custom Operators     | :negative_squared_cross_mark:        | :heavy_check_mark:
Enum types           | :heavy_check_mark:                   | :heavy_check_mark:
Immutability         | Limited, `readonly` keyword          | :heavy_check_mark:
Function Arguments Immutability | Mutable                   | Immutable
Full DOM API         | :heavy_check_mark:                   | :heavy_check_mark:
NodeJS integration   | :heavy_check_mark:                   | :heavy_check_mark:
Generics             | :heavy_check_mark:                   | :heavy_check_mark:
Type inference       | :heavy_check_mark:                   | :heavy_check_mark: 
Closures             | :heavy_check_mark:                   | :heavy_check_mark:
Object-Oriented      | :heavy_check_mark:                   | :heavy_check_mark:
Methods              | :heavy_check_mark:                   | :heavy_check_mark:
Exceptions           | :heavy_check_mark:                   | :heavy_check_mark:
Anonymous Functions  | :heavy_check_mark:                   | :heavy_check_mark: 
Arrow Functions      | :heavy_check_mark:                   | :heavy_check_mark:
Array Comprehensions  | :heavy_check_mark:                  | :heavy_check_mark:
Formatted String Literals | :heavy_check_mark:              | :heavy_check_mark: 
FFI                  | :heavy_check_mark: JS only           | :heavy_check_mark: C/C++/JS
Async                | :heavy_check_mark:                   | :heavy_check_mark:
Regex                | :heavy_check_mark:                   | :heavy_check_mark:
Self-Documentation comments | :heavy_check_mark:            | :heavy_check_mark: 
Package Publishing   | :heavy_check_mark:                   | :heavy_check_mark: 
Package Manager      | :heavy_check_mark:                   | :heavy_check_mark: 
Code AutoFormatter   | :heavy_check_mark: via NPM           | :heavy_check_mark: Nimpretty
File extensions      | .ts, .tsx                            | .nim, .nims


## Variables

Creating a new variable uses `var` or `let` or `const`.
Nim has immutability and compile-time function execution.
You can assign functions to variables.
`const` is different from TypeScript by being truly immutable.

| Declaration | Compile-Time | Run-Time | Immutable | Requires Assignment |
|-------------|--------------|----------|-----------|---------------------|
`var`         | :negative_squared_cross_mark: | :heavy_check_mark: | :negative_squared_cross_mark: |  :negative_squared_cross_mark: |
`let`         | :negative_squared_cross_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
`const`       | :heavy_check_mark: | :negative_squared_cross_mark: | :heavy_check_mark: | :heavy_check_mark: |

If you are just starting from scratch, you can use `var` while learning, it will not produce an error for doing so, until you learn more.


### Ternary operators

```javascript
conditional ? "result0" : "result1"
```
:arrow_up: TypeScript :arrow_up: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :arrow_down: Nim :arrow_down:
```nim
if conditional: "result0" else: "result1"
```

You probably notice that the *Ternary Operator* is just an `if..else` inline.


## Anonymous Functions

```javascript
var variable = (() => {
    return var1 + var2
})();
```
:arrow_up: TypeScript :arrow_up: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :arrow_down: Nim :arrow_down:
```nim
var variable = (proc (var1, var2: int): int = var1 + var2)
```

[Anonymous Functions on Nim](https://nim-lang.org/docs/manual.html#procedures-anonymous-procs) are basically a function without a name and surrounded by parens.


## This

`this` on Nim does not have a fixed or hardcoded naming, so you may see some code using `self`, 
Nim only cares about it being the first argument. `this` or `self` is immutable by default.

```nim
type Kitten = object
proc purr(this: Kitten) = echo "Purr Purr" # this
proc meow(self: Kitten) = echo "Meow Meow" # self
```


## Arrow Functions

Nim has Arrow Functions, they are syntax sugar for normal functions,
lets convert the Kitten example to use Arrow Functions.

```nim
type Kitten = object
let purr = (this: Kitten) => echo "Purr Purr" # this
let meow = (self: Kitten) => echo "Meow Meow" # self
```

If you dont need to pass any argument, just dont pass anything.
```nim
let purr = () => echo "Purr Purr" # No arguments
```

- Using Arrow Functions requires `import sugar`, on Nim syntax sugar is on the `sugar` module.


## Compile-Time Function Execution

Nim has Compile-Time Function Execution that allows you to run *Backend-like* code at compile-time and use it on Frontend at run-time.
Compile-time FFI is also possible. Most code that works at compile-time and NimScript also tends to work for Frontend.

Example: [Compile-time recursive file system walk module.](https://nim-lang.github.io/Nim/oswalkdir.html)


## Svelte

Nim has some similarities with Svelte for Frontend, but at the time of writing Svelte does not fully supports TypeScript.
You can think of Nim like a Svelte but with TypeScript like static typing and a whole Backend ecosystem.
Svelte can not do Backend (is not designed to).


## Build Modes

When your code is ready for production you should use a Release build,
you can add to the compile command ` -d:release `.

Feature    | Release Build                 | Debug Build                   |
-----------|-------------------------------|-------------------------------|
Speed      | Fast                          | Slow                          
File Size  | Small                         | Big                           
Optimized  | :heavy_check_mark:            | :negative_squared_cross_mark: 
Tracebacks | :negative_squared_cross_mark: | :heavy_check_mark: 
Run-time checks | :negative_squared_cross_mark: | :heavy_check_mark: 
Compile-time checks | :heavy_check_mark:  | :heavy_check_mark: 
`assert`   | :negative_squared_cross_mark: | :heavy_check_mark: 
[`doAssert`](https://nim-lang.org/docs/assertions.html#doAssert.t%2Cuntyped%2Cstring) | :heavy_check_mark:  | :heavy_check_mark: 


[ :arrow_up: :arrow_up: :arrow_up: :arrow_up: ](#Comparison "Go to top")
