### `:`  Definitions

> The binding of an identifier (name or key) to a value

- A _name_ is as specified in [na](https://github.com/kesh-lang/na#names)
- A _key_ may be a name, a string, a whole number or a symbol
- Definitions are made within:
  - Blocks (names only)
  - Tuples (names only)
  - Collections (keys)

### `()` Tuples

> A finite sequence (or grouping) of values

- A 0-tuple represents the absence of value
- A 1-tuple represents the value itself
- An n-tuple of 2 or more values represents the sequence of those values
  - Values are implicitly indexed using whole numbers, in ascending order starting from `0`
  - Values may also be _named_, in addition to their index
  - If a value is provided by an existing name, that name becomes the value's name in the tuple, unless a name is explicitly given

### `[]` Collections

> A data structure of either linear or associative values

- Values are bound to keys within a collection
- A value that is given a key is a `field`
- A value that is not given a key is an `item`
  - A consecutive sequence of items are implicitly keyed using whole numbers, in ascending order, starting from `0`
- If a collection begins with a field, it is an `Object`
  - Item(s) must follow field(s)
- If a collection begins with an item, it is an `Array`
  - Field(s) must follow item(s)
- A collection may be the prototype of another collection through delegation

### `{}` Blocks

> A finite sequence of expressions

- When evaluated, it produces the value of its last evaluated expression
- Values may be _named_ within the block
- Names are lexically scoped at the block level
- A file is a module is a block

### `->` Functions

> A callable unit of computation

- A function maps a parameter definition (in the shape of a _tuple_) to an expression (often in the shape of a _block_)
- When applied to a value (an argument), the function's expression is evaluated
  - First, the argument is unpacked into the parameter definition, creating name bindings within the function's scope
  - A function may take any number of values (arguments) by using a tuple
  - Function application has closure
- A function is (also) a collection, and is therefore a first-class citizen
