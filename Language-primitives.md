### `: ` Naming

- Naming is a fundamental construct for thinking about and managing values
- A value (possibly from an expression) on the right hand side is bound to a name on the left hand side
- A name can only be bound to a value once (single assignment) within a context (tuple, collection, block or function)
- Further syntax rules and semantics may vary by context

### `()` Tuples 

- A tuple is a sequence of values
- A 0-tuple represents the absence of value
- A 1-tuple represents the value itself
- An n-tuple of 2 or more values represents the sequence of those values
  - Values are implicitly named using whole numbers in ascending order starting from `0`
  - A value that is specified using an identifier is also implicitly bound to the name of that identifier
    - Alternatively, a value may be explicitly named with a new identifer

### `[]` Collections

- Collection is a fundamental data structure
- Values may be bound to a name within a collection
  - A names may be an identifier, string, whole number or symbol
- A collection of values whose names are whole numbers is an array
  - A collection of values specified without names is implicitly named using whole numbers in ascending order starting from `0`
- A collection may be the prototype of another collection through delegation

### `{}` Blocks

- Block is a fundamental unit of computation
- A block is a sequence of expressions that in total evaluates to the value of its last evaluated expression
- Values may be bound to identifier names within a block, being lexically scoped at the block level
- A file is a module is a block

### `->` Functions

- Function is the fundamental _callable_ unit of computation
- A function maps a parameter definition (in the shape of a _tuple_) to an expression (often in the shape of a _block_)
- When applied to a value, a function's expression is evaluated with the value becoming its argument
  - A function application has closure
  - A function may accept any number of values by using a tuple as the argument
- A function is also a collection, and therefore a first-class citizen
