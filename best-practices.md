# Best Practices

Community maintained "best practice" random suggestion guide. TLDR style, arbitrary order, for any level of skills.

- Use 2 spaces indent.
- [Use `func` if possible.](https://nim-lang.github.io/Nim/manual.html#procedures-func)
- [Use `auto` instead of `any`.](https://github.com/nim-lang/RFCs/issues/281#issue-737225894)
- [Use `self` instead of `this`.](https://github.com/nim-lang/Nim/pull/16927#issue-567131544)
- Use `const` and `let` if possible.
- Put your types near the top of the file.
- Use `import` for **public** code, instead of `include`.
- Use `include` for **unittesting private code**, instead of `import`.
- [Use Testament](https://nim-lang.github.io/Nim/testament.html) instead of `unittest`.
- [Use `runnableExamples` for documentation.](https://nim-lang.github.io/Nim/system.html#runnableExamples%2Cstring%2Cuntyped)
- Use `tuple` to return multiple values of different types.
- Use standard library imports prefixed with `std/`, like `std/os`, etc.
- Use `when isMainModule:` so the code works as library and executable.
- Design your code to work in-place, then [out-place if needed using `sugar.dup`.](https://nim-lang.github.io/Nim/sugar.html#dup.m%2CT%2Cvarargs%5Buntyped%5D)
- Prefer in-place functions, example `sort` instead of `sorted` if appropriate.
- [Use `options` for optional types and optional returns, `Option` is lightweight.](https://nim-lang.github.io/Nim/options.html#basic-usage)
- Use `Natural` or `Positive` as argument or input type for non-negative integers.
- Use `char` overload to operate on single letters, example `"foo" & '\n'` instead of `"foo" & "\n"`.
- For Debugging mark your code with `{.deprecated.}` **Temporarily** to find where a function is used.
- For Debugging `echo`, `repr`, `astToStr`, `assert`, `expandMacros`, `expandArc` are useful.
- For Macros use `quote do:` instead of `parseStmt` and string ops.
- For designing new Macros, write the code you want to generate inside a `dumpAstGen` block and check the macro printed.
- Use `string` to represent strings, ASCII or Unicode, that are not raw binary blobs.
- Use `seq[byte]` to represent raw binary blobs, that are not strings ASCII or Unicode.
- Use `func` and `proc` even for OOP, do not use `method` because most code can be done without `method`.
- Use `nimble init` or a "repo template" to start a new project.
- Use code comments with `FIXME`, `NOTE`, `OPTIMIZE`, `TODO` so IDE, [editors](https://marketplace.visualstudio.com/items?itemName=ExodiusStudios.comment-anchors) and [GitHub Actions can read them.](https://github.com/marketplace/actions/todo-to-issue)
- For documentation it is generally advised to use descriptive third person present tense with proper punctuation.
- For documentation the first paragraph of a doc comment must be a Summary, it must concisely define purpose and functionality.
- Do NOT use `distinct tuple`.
- Do NOT use `float` for money.
- Do NOT use `discard` on a `Future`.
- Do NOT use all caps on error messages.
- Do NOT add **unused** label names to `block`.
- Do NOT use exclamation marks on error messages.
- Do NOT use variable names on all uppercase, unless it is for FFI purposes.
- Do NOT use `Natural` nor `Positive` as return type for integers, use `int` or `uint` as return type instead.
- Do NOT use `try` blocks with lots of `except` branches, use explicit control flow instead.
- Do NOT repeat `&` too much to concatenate strings, use `add` instead.
- Do NOT repeat `&` too much to format strings, use `strformat` instead.
- Do NOT hardcode `randomize()` when coding API libs with `random`, let users call it, to avoid repeated calls to `randomize()`.

See also:
- https://nim-lang.github.io/Nim/nep1.html
