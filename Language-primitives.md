### `()` Tuples

> A finite sequence (or grouping) of values

- A 0-tuple represents the absence of value
- A 1-tuple represents the value itself
- An n-tuple of 2 or more values represents the sequence of those values
  - Values are implicitly named using whole numbers in ascending order starting from `0`
  - A value that is specified using an identifier is also implicitly bound to the name of that identifier
  - A value may also be explicitly bound to a new name (identifer)

### `[]` Collections

> A data structure of either linear or associative values

- Values are bound to names within the collection
  - A name may be an identifier, a string, a whole number or a symbol
- If a collection begins with values whose names are an unbroken sequence of whole numbers, it is an `Array`
  - If the names are omitted, the values are implicitly named using whole numbers in ascending order starting from `0`
- If a collection begins with a value that is explicitly named, the rest of its values must also be explicitly named, and it is an `Object`
- A collection may be the prototype of another collection through delegation

### `{}` Blocks

> A finite sequence of expressions

- When evaluated, it produces the value of its last evaluated expression
- Values may be bound to identifier names within the block
- Names are lexically scoped at the block level
- A file is a module is a block

### `->` Functions

> A callable unit of computation

- A function maps a parameter definition (in the shape of a _tuple_) to an expression (often in the shape of a _block_)
- When applied to a value (argument), the function's expression is evaluated
  - First, the argument is unpacked into the parameter definition, creating name bindings within the function's scope
  - A function may take any number of values (arguments) by using a tuple
  - A function application has closure
- A function is (also) a collection, and is therefore a first-class citizen
