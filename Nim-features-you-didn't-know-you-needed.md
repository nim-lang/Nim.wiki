- Implicit range type:
```nim
var a: 0 .. 3 = 2 # ok
a = 6 # error

type
  Test = object
    port: 1 .. 65535

let t = Test(port: 70000) # error
```
- Lvalue type conversion for distinct or equivalent types, better explained with code:
```nim
type
  Dollar = distinct int

var a = 5.Dollar
int(a) = 3
```
Documented in https://nim-lang.org/docs/manual.html#type-relations-convertible-relation (last sentence in that section)