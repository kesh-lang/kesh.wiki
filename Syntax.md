    block > line > (declaration >) expression

## Lines

- Code is evaluated line-by-line, top to bottom
- A sequence of lines are separated by either a newline or a comma `,`

## Blocks

- A block `{}` consists of lines. There are two types of lines:
  1. [Declaration](https://en.wikipedia.org/wiki/Declaration_(computer_programming)) lines
  2. [Expression](https://en.wikipedia.org/wiki/Expression_(computer_science)) lines
- A block's value is the value of its last evaluated expression line
- A block is itself an expression

## Collections

- A collection `[]` consists of lines. Depending on the collection type, its lines are either:
  1. [Declaration](https://en.wikipedia.org/wiki/Declaration_(computer_programming)) lines, for objects
  2. [Expression](https://en.wikipedia.org/wiki/Expression_(computer_science)) lines, for other types
- A collection  [reference](https://en.wikipedia.org/wiki/Reference_(computer_science))

## Tuples

- A tuple `()` consists of expression lines only
- A tuple's value is a reference, although it would ideally be a value

