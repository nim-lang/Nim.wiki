Works (and tested) with ARC
- https://github.com/zevv/npeg
- https://github.com/yglukhov/variant
- https://github.com/yglukhov/nimpy
***

Works (and tested) with ORC
- https://github.com/bung87/htmlparser

***

Works with ARC (as of writing)
- https://github.com/StefanSalewski/gintro
- https://github.com/treeform/typography
- https://github.com/bluenote10/NimData
- https://github.com/alehander92/gara
- https://github.com/GULPF/timezones
- https://github.com/bluenote10/NimSvg
- https://github.com/jangko/nimAES
- https://github.com/narimiran/itertools
- https://github.com/jangko/nimpdf
- https://github.com/vindaar/seqmath
- https://github.com/vindaar/shell

***

Works with ORC (as of writing)
- https://github.com/nim-lang/irc - https://github.com/nim-lang/Nim/issues/14207

***

Won't work in arc without changes in the libraries:
- https://gist.github.com/Yardanico/5a9f7e9842101443ebf662c58340f406#gistcomment-3289689:
  - https://github.com/brentp/hts-nim doesn't work https://github.com/nim-lang/Nim/issues/14226 
  - https://github.com/brentp/mosdepth doesn't work because hts-nim doesn't work

***

A bug or not yet sure:
- https://github.com/trustable-code/NiGui - https://github.com/nim-lang/Nim/issues/14233
- https://github.com/nim-lang/Nim/issues/13997 :
  - persvector: because of `deepCopy` here: 
    https://github.com/PMunch/nim-persistent-vector/blob/master/persvector.nim#L56
  - ggplotnim: partly because of the above two, and also because of a similar thing regarding `deepCopy`.
  - parsetoml: uses deepCopy too
  - arraymancer: known, issue here: https://github.com/mratsim/Arraymancer/issues/423
- https://github.com/nitely/nim-regex (compiler error in C backend) - https://github.com/nim-lang/Nim/issues/14224
- nimsuggest - compiles if you put ~10 {.nosinks.}, but fails for the first nimsuggest test.
- https://github.com/PMunch/nimlsp - doesn't work as it depends on nimsuggest
- https://github.com/cheatfate/nimcrypto - https://github.com/nim-lang/Nim/issues/14219
- https://github.com/oprypin/nim-random - https://github.com/nim-lang/Nim/issues/14219