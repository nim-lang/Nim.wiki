# Table Of Contents

|                                     |                              |                                           |                                             |      
|:-----------------------------------:|:----------------------------:|:-----------------------------------------:|:-------------------------------------------:|
| [Comparison](#Comparison)           | [Variables](#Variables)      | [Ternary operators](#Ternary-operators)   | [Anonymous Functions](#Anonymous-Functions) |
| [Arrow Functions](#Arrow-Functions) | [This](#this)                | [Server-Side Render](#Server-Side-Render) | [Client-Side Render](#Client-Side-Render)   |
| [Svelte](#Svelte)                   | [Parcel](#Parcel)            | [CommonJS](#CommonJS)                     | [WebGL GUI](#WebGL-GUI)                     |
| [Electron](#Electron)               | [React](#React)              | [WebAssembly](#WebAssembly)               | [Build Modes](#Build-Modes)                 |
| [Minification](#Minification)       | [Obfuscation](#Obfuscation)  | [Compile-Time Function Execution](#Compile-Time-Function-Execution) | [JavaScript Interoperability](#JavaScript-Interoperability) |
| [Interoperability Template](#Interoperability-Template) | [Regular Expressions](https://nim-lang.github.io/Nim/jsre.html) | [Pragmas for Interoperability](#useful-pragmas-for-interoperability) | [HTML/CSS WYSYWIG Editor for Nim](#htmlcss-wysywig-editor-for-nim) |
| [Cheatsheet PDF](https://www.overleaf.com/read/svnxffsjvscy) | [Run in NodeJS](#nodejs-compatibility) | [BigInt](https://nim-lang.github.io/Nim/jsbigints.html) | [Fetch](https://nim-lang.github.io/Nim/jsfetch.html) |
| [Best Practices](https://github.com/nim-lang/Nim/wiki/best-practices#best-practices) | | | |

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
Version (Major)      | `3.x`                                | `1.x`
Typing               | Static, ["provably correct" types](https://github.com/Microsoft/TypeScript/wiki/TypeScript-Design-Goals#non-goals) | Static, Strong, Inferred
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
Run-time Checks      | :negative_squared_cross_mark:        | :heavy_check_mark:
Side Effects Tracking | :negative_squared_cross_mark:       | :heavy_check_mark:
Enum types           | :heavy_check_mark:                   | :heavy_check_mark:
Immutability         | Limited, `readonly` keyword          | :heavy_check_mark:
Function Arguments Immutability | Mutable                   | Immutable
Full DOM API         | :heavy_check_mark:                   | :heavy_check_mark:
`console.log()` anywhere | :question: Compiler complains | :heavy_check_mark:
`console.assert()` anywhere | :question: Compiler complains | :heavy_check_mark:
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

| Declaration | Compile-Time | Run-Time | Immutable | Requires Assignment | AutoInitialized |
|-------------|--------------|----------|-----------|---------------------|-----------------|
`var`         | :negative_squared_cross_mark: | :heavy_check_mark: | :negative_squared_cross_mark: |  :negative_squared_cross_mark: | :heavy_check_mark: |
`let`         | :negative_squared_cross_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
`const`       | :heavy_check_mark: | :negative_squared_cross_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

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

```typescript
var variable = ((var1: number, var2: number) => {
    return var1 + var2
})();
```
:arrow_up: TypeScript :arrow_up: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :arrow_down: Nim :arrow_down:
```nim
var variable = (proc (var1, var2: int): int = var1 + var2)
```

[Anonymous Functions in Nim](https://nim-lang.org/docs/manual.html#procedures-anonymous-procs) are basically a function without a name and surrounded by parens.


## This

`this` in Nim does not have a fixed or hardcoded naming, so you may see some code using `self`, 
Nim only cares about it being the first argument. `this` or `self` is immutable by default.

```nim
type Kitten = object
proc purr(this: Kitten) = echo "Purr Purr" # this
proc meow(self: Kitten) = echo "Meow Meow" # self
```


## Arrow Functions

Nim has Arrow Functions, they are syntax sugar for normal functions. Using Arrow Functions requires `import sugar`.

Lets convert the Kitten example to use Arrow Functions.

```nim
import sugar
type Kitten = object
let purr = (this: Kitten) => echo "Purr Purr" # this
let meow = (self: Kitten) => echo "Meow Meow" # self
```

If you do not need to pass any argument, just do not pass anything.
```nim
import sugar
let purr = () => echo "Purr Purr" # No arguments
```

You can use function names with your Arrow Functions:
```nim
functionName(argument0, argument1: int) => argument0 + argument1
another_name(argument0, argument1: int) => argument0 + argument1
```

You can use Pragmas on your Arrow Functions:
```nim
let functionName = () {.inline.} => 42
let another_name = () {.inline.} => 42
```

You can use function names *and* Pragmas on your Arrow Functions:
```nim
function_name(argument0, argument1: int) {.noSideEffect.} => argument0 + argument1
let variab = (argument0, argument1: int) {.noSideEffect.} => argument0 + argument1
```

- [Note that `.then()` and `.catch()` works for Async code.](https://github.com/nim-lang/Nim/pull/16871#issue-564361569)


## Server-Side Render

Nim Source Code Filters NimF does server-side rendering of templates, 
a powerful templating engine on standard library.

Nim Source Code Filters use a header like a SheBang `#?stdtmpl` and the file extension `*.nimf`,
then everything inside is just normal Nim code with the prefix `#`,
they are usually functions that return a string,
functions can use normal string operations and formatting,
they get compiled into normal Nim code, providing excellent performance.

```nim
#?stdtmpl
#func generateXML(name, age: string): string =
<xml>
  <name> $name </name>
  <age>  $age  </age>
</xml>
```

**Hello World, Server-Side, with Karax:**

```nim
import karax/[karaxdsl,vdom]
writeFile "app.html", $(block: buildHtml(tdiv):
  h1: text"Hello World"
  p: text"Compile:  nim r file.nim ")
```

**Hello World, Server-Side with Bulma CSS and Karax:**

```nim
include prelude
import karax / [karaxdsl, vdom]

writeFile "example.html", $(block: buildHtml(tdiv):

  link(href="https://cdn.jsdelivr.net/npm/bulma@0.9.1/css/bulma.min.css", rel="stylesheet")

  section(class="section"):
    tdiv(class="container"):
      h1(class="title"):
        text"Welcome"

      button(class="button is-success"): text"Example"

      ol(class="ol"):
        li: text"Item 0"
        li: text"Item 1"

      code(class="code"): text"""echo "Hello World" """
)
```


## Client-Side Render

[Karax](https://github.com/pragmagic/karax) does Client-Side Render in Nim, it can do Server-Side render too, includes local dev server, among other really cool things.

**Hello World, Client-Side**

```nim
include karax/prelude
setRenderer (func(): auto = buildHtml(tdiv): text"Hello World")
```

![Karax Clien Side Render](https://raw.githubusercontent.com/juancarlospaco/nim-presentation-slides/master/karax.png)

- https://github.com/pragmagic/karax


## Compile-Time Function Execution

Nim has Compile-Time Function Execution that allows you to run *Backend-like* code at compile-time and use it on Frontend at run-time.
Compile-time FFI is also possible. Most code that works at compile-time and NimScript also tends to work for Frontend.

Example: [Compile-time recursive file system walk module.](https://nim-lang.github.io/Nim/oswalkdir.html)


## Svelte

Nim has some similarities with Svelte for Frontend, but at the time of writing Svelte does not fully supports TypeScript.
You can think of Nim like a Svelte but with TypeScript like static typing and a whole Backend ecosystem.
Svelte can not do Backend (is not designed to).

- Svelte inspired Nim Frontend https://mildred.github.io/nclearseam

Note: [Svelte added TypeScript](https://svelte.dev/blog/svelte-and-typescript)


## Parcel

Theres a Nim module for ParcelJS support: 

https://github.com/nepeckman/parcel-plugin-nim#parcel-plugin-nim

## CommonJS

Theres a Nim module for CommonJS support: 

https://github.com/nepeckman/jsExport.nim#jsexportnim


## WebGL GUI

Cross-platform GUI framework with WebGL target, compiles your GUI to WebGL:

https://github.com/yglukhov/nimx#nimx--


## Electron

You can run Nim inside Electron.

You can also use cross-platform tiny (1 `.h` file) and fast (C code) WebView:
- https://github.com/juancarlospaco/webgui#buit-in-dark-mode
- https://github.com/oskca/webview#webview-for-nim

WIISH also provides a similar cross-platform WebView, with other targets too:
https://github.com/iffy/wiish#features

If it is not mandatory to be a JavaScript-only GUI, 
and you just need a GUI that works on Windows/Linux/Mac,
then you have even more alternatives to try:
- https://github.com/yglukhov/nimx#nimx--
- https://github.com/filcuc/nimqml#nimqml
- https://github.com/ba0f3/uibuilder.nim#uibuildernim
- https://github.com/khchen/wNim#wnim
- https://github.com/trustable-code/NiGui#nigui
- https://github.com/johnnovak/illwill#main-features
- https://github.com/stefansalewski/gintro
- https://github.com/nim-lang/ui#ui
- https://github.com/zacharycarter/nimgui#nimgui


## React 

ReactJS for Nim:

https://github.com/andreaferretti/react.nim#reactnim


## WebAssembly

You can compile your Nim code to WebAssembly using:

- [Clang WASM target](https://clang.llvm.org) OR 
[Emscripten](https://emscripten.org) OR 
[NLVM](https://github.com/arnetheduck/nlvm#introduction).

For compiling your project to WebAssembly see:

- https://github.com/def-/nimes#nimes-nes-emulator-in-nim-
- https://github.com/arnetheduck/nlvm#introduction
- https://github.com/2vg/nim-wasm-example
- https://github.com/yglukhov/nimwasmrt#wasmrt-


## Build Modes

When your code is ready for production you should use a Release build,
you can add to the compile command ` -d:release -d:danger `.

Feature    | Release Build                 | Debug Build                   |
-----------|-------------------------------|-------------------------------|
Speed      | Fast                          | Slow                          
File Size  | Small                         | Big                           
Optimized  | :heavy_check_mark:            | :negative_squared_cross_mark: 
Tracebacks | :negative_squared_cross_mark: | :heavy_check_mark: 
Run-time checks | :heavy_check_mark:       | :heavy_check_mark: 
Compile-time checks | :heavy_check_mark:   | :heavy_check_mark: 
`assert`   | :negative_squared_cross_mark: | :heavy_check_mark: 
[`doAssert`](https://nim-lang.org/docs/assertions.html#doAssert.t%2Cuntyped%2Cstring) | :heavy_check_mark:  | :heavy_check_mark: 


## Minification

Nim does *not* Minify the compiled JavaScript by default.

Nim typically compiles to very small file sizes when builds for release, 
thanks to Dead Code Elimination only the used symbols of each Nim module gets compiled and is present on the output file,
if you import a module and is unused it will not exist on the output file 
(and a Hint shows on the terminal about unused import).

Nim uses spaces as indentation.
Basically you are good to go with the JavaScript file that Nim compiles.

Alternatively you can use any other minifier software to do that kind of post-processing of JavaScript.


## Obfuscation

Nim does *not* obfuscate the compiled JavaScript by default.

If you want to obfuscate the compiled JavaScript, you can control the name mangling, 
among other more useful features using `{.exportc.}` pragma, to use the mangling as obfuscator.

```nim
var variable {.exportc: "lkfnjmgkw3du4905r3q2ep8n4urfp34w2efltgvepotik132qm0".} = false
proc funct() {.exportc: "kl34jgo9liw35e4atr8i30q2rk1fipkpfrsdofir93o2qujfoks".} = echo 42
```

Compiles to:
```javascript
var lkfnjmgkw3du4905r3q2ep8n4urfp34w2efltgvepotik132qm0 = false;

function kl34jgo9liw35e4atr8i30q2rk1fipkpfrsdofir93o2qujfoks() {
  rawEcho("42");
}
```

You use the human friendly names `variable` and `funct`, while the code compiles to the obfuscated names.

Nim will not lose track of the names, you can generate the obfuscated names with any random algo of your own.

Alternatively you can use any other obfuscator software to do that kind of post-processing of JavaScript.


# JavaScript Interoperability

Nim can directly interoperate with JavaScript, here is how you can create your own libs.

There is no additional performance cost, the compiler will just emit the code you want.

As minimal as possible example, not too useful but explains as simple as possible:

```nim
func functionName(argument: SomeNumber) {.importjs: """ console.log(#) """.}
```

- `#` is replaced by arguments by index, starting at index 0, if any.
- `@` is replaced by all remaining arguments, if any, separated by comma.
- `$$` to escape a single `$` on string or Regex.
- `$1` is replaced by the current function name.
- Argument types and return types are Nim types, from std lib or your own custom.
- `importcpp` is sometimes used as `importjs`.
- You can use `openArray` *as return type* on functions, it will return `array` instead of `seq`.
- Print to console using vanilla JavaScript `console.log()` and similar.
- [Ensure that DOM is ready](https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState#Examples) using vanilla JavaScript `(function(){  ...  })();`.
- [Enforce Strict Mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode) using vanilla JavaScript `"use strict";`.
- https://nim-lang.org/docs/manual.html#implementation-specific-pragmas-importjs-pragma
- If the function has no arguments, then `@` generates nothing (empty).
- If the function has no arguments, then `#` produces an error.
- Note that with `@` commas are automatically inserted, with `#` you must add the commas.
- You can use multi-line strings for the patterns.
- You can use `strformat` for the patterns, but you must import `strformat`.

Lets compile this tiny example to JavaScript target:

```nim
func functionName(argument0, argument1: SomeNumber) {.importjs: """ console.log(#, #) """.}

functionName(42, 9)
```
:arrow_up: Nim :arrow_up: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :arrow_down: JavaScript :arrow_down:
```javascript
console.log(42, 9);
```

If you need to use *named* arguments you can use `{.emit.}` pragma:

```nim
func functionName(namedArgument: int) = {.emit: """ console.log( `namedArgument` ); """.}
```

- ``` `namedArgument` ``` is replaced by arguments *by name*.
- Argument types and return types are Nim types, from std lib or your own custom.
- Print to console using `console.log()` and similar.
- You can use `openArray` *as return type* on functions, it will return `array` instead of `seq`.
- [Ensure that DOM is ready](https://developer.mozilla.org/en-US/docs/Web/API/Document/readyState#Examples) using vanilla JavaScript `(function(){  ...  })();`.
- You can use `"use strict"` if you want, but it may not have effect.
- The rest is similar to `importjs`, as explained above.
- https://nim-lang.org/docs/manual.html#implementation-specific-pragmas-emit-pragma

Lets compile this tiny example to JavaScript target:

```nim

func functionName(namedArgument, otherArgument: int) = {.emit: """
  console.log( `namedArgument`, `otherArgument` );
""".}

functionName(42, 99)
```
:arrow_up: Nim :arrow_up: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :arrow_down: JavaScript :arrow_down:
```javascript
function function_name(named_argument, other_argument) {
  console.log( named_argument, other_argument );
}

function_name(42, 99);
```

More Examples:

```nim

func example0(argument0, argument1, argument2: SomeNumber | string) {.importjs: """
(function () {
  "use strict";
  console.log('Argument0 = ' + #, 'Argument1 = ' + #, 'Argument2 = ' + #);
})(); """.}

func example1(foo, bar, baz: SomeNumber) = {.emit: """
  console.log('foo = ' + `foo`, 'bar = ' + `bar`, 'baz = ' + `baz`);
""".}

```

## Useful Pragmas for Interoperability

- [`{.importjs.}` import JavaScript.](https://nim-lang.github.io/Nim/manual.html#implementation-specific-pragmas-importjs-pragma)
- [`{.compiletime.}` Force code to run at compile-time.](https://nim-lang.github.io/Nim/manual.html#pragmas-compiletime-pragma)
- [`{.exportc.}` Escape Name Mangling (for Debug, Obfuscation, etc).](https://nim-lang.github.io/Nim/manual.html#foreign-function-interface-exportc-pragma)
- [`{.emit.}` Emit code directly with passed arguments.](https://nim-lang.github.io/Nim/manual.html#implementation-specific-pragmas-emit-pragma)
- [`{.varargs.}` Force a function to accept several arguments.](https://nim-lang.github.io/Nim/manual.html#foreign-function-interface-varargs-pragma)
- [`{.hint.}` Human-friendly colored messages at compile-time that generates no code.](https://nim-lang.github.io/Nim/manual.html#pragmas-hint-pragma)
- [`{.warning.}` Human-friendly colored messages at compile-time that generates no code.](https://nim-lang.github.io/Nim/manual.html#pragmas-warning-pragma)
- [`{.codegendecl.}` Emit code directly on code generator.](https://nim-lang.github.io/Nim/manual.html#implementation-specific-pragmas-codegendecl-pragma)
- [`{.noinit.}` Escape implicit variable auto-initialization.](https://nim-lang.github.io/Nim/manual.html#statements-and-expressions-var-statement)
- [`{.discardable.}` Allow to discard unused return values (for debug, quick prototyping, etc).](https://nim-lang.github.io/Nim/manual.html#statements-and-expressions-discard-statement)
- [`{.noreturn.}` Force a function to never return](https://nim-lang.github.io/Nim/manual.html#pragmas-noreturn-pragma)
- [`{.asmnostackframe.}` Force a function to not have the `result = ` auto-injected, useful with `{.emit.}`](https://nim-lang.github.io/Nim/manual.html#pragmas-asmnostackframe-pragma)
- [`{.injectStmt.}` Inject code before every other statement in the current module.](https://nim-lang.github.io/Nim/manual.html#implementation-specific-pragmas-injectstmt-pragma)
- [Pragmas are just `macro`, so you can create your own.](https://nim-lang.github.io/Nim/manual.html#userminusdefined-pragmas-macro-pragmas)

**See also:**

- [`static:` / `static()` Force a block of code to run at compile-time.](https://nim-lang.github.io/Nim/manual.html#statements-and-expressions-static-statementslashexpression)
- [`when` Compile-time `if`](https://nim-lang.github.io/Nim/manual.html#statements-and-expressions-when-expression)
- [`jsre` module for an example of actual code.](https://github.com/nim-lang/Nim/blob/devel/lib/js/jsre.nim)
- [`jsconsole` module for an example of actual code.](https://github.com/nim-lang/Nim/blob/devel/lib/js/jsconsole.nim)


# Interoperability Template

- Nim "code template" pseudocode that you can *Edit* to create your own JavaScript libs:

```nim

func functionName(argument: SomeNumber | string | bool): SomeNumber {.importjs: """
(function () {
  "use strict";

  console.log("CODE HERE");
  console.log(#);
  return 42;

})(); """, exportc: "functionName".}  ## Documentation Comment.


func functionName2(namedArgument: SomeNumber | string | bool): SomeNumber = {.emit: """

  console.log("CODE HERE");
  console.log( `namedArgument` );
  return 42;

""", exportc: "functionName2".}  ## Documentation Comment.


```


# HTML/CSS WYSYWIG Editor for Nim

This is a community maintained open source project thats a HTML/CSS WYSYWIG Editor with Nim Support without JavaScript required,
for creating [Source Code Filter starter templates](https://nim-lang.org/docs/filters.html) (similar to Pug templating, etc),
so you dont have to start by hand with an empty blank file, not meant to produce a "finished" page but a template to edit.
Ideas to make it more useful welcome. Pull Requests welcome.

- Drag&drop your components in the page and press the "View Code" green button.
- Documentation of each component clicking on the "?" link.
- Ready-made full-page templates on the "Templates" category.

### Spectre CSS

Uses [Spectre CSS because it wont need third-party JavaScript libraries, is 9 Kilobytes, pure CSS, JavaScript framework agnostic.](https://picturepan2.github.io/spectre/experimentals/viewer-360.html#viewer-360) 

![](https://raw.githubusercontent.com/juancarlospaco/grapespectre/master/screenshot2.png)

- https://juancarlospaco.github.io/grapespectre

### Bulma CSS

Uses [Bulma CSS because it wont need third-party JavaScript libraries, pure CSS, JavaScript framework agnostic.](https://bulma.io/documentation) 

![](https://raw.githubusercontent.com/juancarlospaco/grabulma/master/screenshot.png)

- https://juancarlospaco.github.io/grabulma


## NodeJS Compatibility

- [NodeJS Standard Library for Nim](https://github.com/juancarlospaco/nodejs#nodejs-standard-library-for-nim)


# More

To not duplicate all documentation here, please continue reading:

- https://github.com/nim-lang/Nim/wiki/Nim-for-Python-Programmers#table-of-contents

It is Python-oriented, but the same concepts also work for Frontend too!.


[ :arrow_up: :arrow_up: :arrow_up: :arrow_up: ](#Table-Of-Contents "Go to top")
