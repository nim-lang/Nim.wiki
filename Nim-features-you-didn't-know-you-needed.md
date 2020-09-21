### Implicit range type:

```nim
var a: 0 .. 3 = 2 # ok
a = 6 # error

type
  Test = object
    port: 1 .. 65535

let t = Test(port: 70000) # error
```

### lvalue type conversion for distinct or equivalent types, better explained with code:

```nim
type
  Dollar = distinct int

var a = 5.Dollar
int(a) = 3
```

Documented in https://nim-lang.org/docs/manual.html#type-relations-convertible-relation (last sentence in that section)

### Using enums as array indexes

Since enums are Ordinal types, they can be used for indexing arrays (this example might not be the best since you can define default string representation for enum values, but might be useful in other cases):

```nim
type
  Values = enum
    String, Int, Float, Other

# Here we explicitly specify indexes
const myArr = [
  String: "some string",
  Int: "some int",
  Float: "some float",
  Other: "something else"
]
echo myArr[Int]

# Or like that
const other: array[Values, string] = [
  "some string", "some int",
  "some float", "something else"
]

echo other[Float]
```

### One interesting example of command invocation syntax:


```nim
# Same as if unlikely(5 > 3)
# or if (unlikely) 5 > 3
if(unlikely) 5 > 3:
  echo "not possible"
else:
  echo "true"

(echo)5 # Same as echo 5 or echo(5)
```

### Try / except expressions

You can use try / except as an expression:

```nim
import strutils

let mystr = "hello"

let myint = try:
  mystr.parseInt()
except ValueError:
  -1

echo myint
```

Documented at https://nim-lang.org/docs/manual.html#exception-handling-try-expression

### Overloading based on the named argument

```nim
proc foo(a: int) =
  echo "argument a: ", a

proc foo(b: int) =
  echo "argument b: ", b

foo(a=1)
foo(b=2)
```

### (Ab)using statement list expressions to allow using parenthesis like braces in Nim:

```nim
proc square(inSeq: seq[float]): seq[float] = (
  result = newSeq[float](len(inSeq));
  for i, v in inSeq: (
    result[i] = v * v;
  )
)

echo square(@[1.0, 2, 3])
```
See https://nim-lang.org/docs/manual.html#statements-and-expressions-statement-list-expression

### Using complex expressions based on other arguments as default arguments in procedures:

```nim
proc mytest(a: string, b = "hello " & $(len(a) + 5)) =  
  echo b

mytest("hello world")
```

That example is a bit stupid, but it gives you an idea of what is possible :)

More complex example which also make use of `static[int]` parameter

```nim
type
  Lexer = object
    buf: seq[string]
    idx: int

func `[]`(l: Lexer, idx: static[int]): string = 
  ## Get token realtive to current position - only works with literal integers
  l.buf[l.idx + idx]

func `[]`(l: Lexer, idx: int = l.idx): string = 
  ## Get current token by default but can get one at specific index if parameter is providede
  l.buf[idx]

func next(l: var Lexer) = inc l.idx

var buf = Lexer(buf: @["hello", "world", "nice"])

echo buf[] # Get current token
echo buf[+2] # Check to next tokens
buf.next() # Move to next token
echo buf[-1] # Prevous
for i in 0 ..< buf.buf.len:
  echo buf[i] # Iterate over all tokens
```


