These are examples of possible [extensions](https://github.com/kesh-lang/kesh/wiki/Documentation#extensions) to the language.

## Mutation

The `mutation` directive allows block names to be redefined and collections to be mutated.

```lua
#kesh 2021 + mutation
```

### Block names

Names in lexical scope may be marked as variable with `let` and redefined with `set`.

```lua
let mutable: #boolean
set mutable: true
```

### Collection fields

Collection fields may also be marked as variable, and redefined using dot notation.

```lua
joe: [ let name: "Joe", age: 27 ]
set joe.name: "Joseph"
```

### Mutable collections

The entire collection may be marked as mutable with the `*` unary operator.

```lua
joe: *[ name: "Joe", age: 27 ]
set joe.name: "Joseph"
set joe.nickname: "Joe"
```

## Globals

The `global` directive enables access to the (mutable) [`global` collection](https://developer.mozilla.org/en-US/docs/Glossary/Global_object).

```lua
#kesh 2021 + mutation + global

set global.answer: 42
answer
--> #number 42
```

## Return

The `return` directive enables the `return` keyword for explicit or early termination of [functions](#functions).

```lua
#kesh 2021 + return

sqrt: (number) ->
    if number < 0
        return
    -- calculate the square root of number
```

## Functional programming

The `fp` directive enables operators that facilitate functional programming.

```lua
#kesh 2021 + fp
```

### Composition operators

```lua
square >> negate >> print  -- forward function composition
print << negate << square  -- backward function composition
```

### Pipe operator

The pipe `|>` and blank `_` operators allow values to be piped into expressions.

```lua
answer: 20
    |> sum(_, 20)
    |> _ + 2
--> #number 42
```

# Definition

The definition of keywords, operators and name modifiers _could_ be done like this (nothing is written in stone):

```lua
#define keyword return: (rhs) -> …
#define postfix-operator ?: (lhs) -> …
#define binary-operator ?: (lhs, rhs) -> …
```
