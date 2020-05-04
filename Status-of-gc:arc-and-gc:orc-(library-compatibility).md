Work with arc/orc:
- [x] https://github.com/treeform/typography
- [x] https://github.com/nim-lang/irc - https://github.com/nim-lang/Nim/issues/14207
- [x] https://github.com/bluenote10/NimData
- [x] https://github.com/alehander92/gara
- [x] https://github.com/GULPF/timezones
- [x] https://github.com/bluenote10/NimSvg
- [x] https://github.com/jangko/nimAES
- [x] https://github.com/narimiran/itertools
- [x] https://github.com/jangko/nimpdf
- [x] https://github.com/vindaar/seqmath
- [x] https://github.com/vindaar/shell

Won't work in arc without changes in the libraries:
- [ ] https://github.com/nim-lang/Nim/issues/13997 :
  - [ ] persvector: because of `deepCopy` here: 
    https://github.com/PMunch/nim-persistent-vector/blob/master/persvector.nim#L56
  - [ ] ggplotnim: partly because of the above two, and also because of a similar thing regarding `deepCopy`.
  - [ ] parsetoml: uses deepCopy too
  - [ ] arraymancer: known, issue here: 
  https://github.com/mratsim/Arraymancer/issues/423

- [ ] https://gist.github.com/Yardanico/5a9f7e9842101443ebf662c58340f406#gistcomment-3289689 :
  - [ ] https://github.com/brentp/hts-nim doesn't work https://github.com/nim-lang/Nim/issues/14226 
  - [ ] https://github.com/brentp/mosdepth doesn't work because hts-nim doesn't work

A bug or not yet sure:
- [ ] https://github.com/nitely/nim-regex (compiler error in C backend) - https://github.com/nim-lang/Nim/issues/14224
- [ ] nimsuggest - compiles if you put ~10 {.nosinks.}, but fails for the first nimsuggest test.
- [ ] https://github.com/PMunch/nimlsp - doesn't work as it depends on nimsuggest
- [ ] https://github.com/cheatfate/nimcrypto - https://github.com/nim-lang/Nim/issues/14219
- [ ] https://github.com/oprypin/nim-random - https://github.com/nim-lang/Nim/issues/14219


