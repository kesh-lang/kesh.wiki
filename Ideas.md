Some more or less loose ideas to be considerated at a later time.

## Nim style naming rules

[Like Nim](https://narimiran.github.io/nim-basics/#_variable_declaration), extend [na's naming rules](https://github.com/kesh-lang/na#names) to also support camelCase.

Unlike Nim, don't have a special exception for the first character, have all names be case insensitive.

```lua
hello-world
hello_world
HELLO_WORLD
helloWorld
HelloWorld
```

## Integers

Add an `#int` type as a subtype of `#number`, something along the lines of [this solution](https://spin.atomicobject.com/2018/11/05/using-an-int-type-in-typescript/).

`/` division of two `#int`s will of course result in a `#number` (a float). The `div` operator enables integer division.

```lua
a: 15  -- inferred as #int
b: 4   -- inferred as #int

a / b
--> #number 3.75

a div b
--> #int 3
```

The `mod` and `rem` operators provide the modulo (floored) and remainder (truncated) of a division, respectively.

```lua
-5 mod 3  --> #int 1
-5 rem 3  --> #int -2
```

Testing for an `#int` is simply `typeof x === 'number' && x % 1 === 0`, and converting to an `#int` is `Number.parseInt(x)`.

`#bigint` should of course also be supported.