# CJupiter.tla

## TypeOK

## Properties to Check
- [x] All csses are (strongly) eventually the same
- [x] cur[r]: always largest node

## FIXME
- [x] Find an error involving 16 states
  - 3 clients + 2 chars
  - sctx error

## Improvement
- [ ] css: edge
  - [ ] using sequence instead of set?
- [ ] sctx: using sequence instead of set

## TODO
- [ ] Refactor CJupiter and AJupiter => Extract common "Jupiter" module
- [ ] Dynamic schedule graph
  - Only in simulation mode?
  - Using Animation Module?
- [ ] Dynamic CSS graph
