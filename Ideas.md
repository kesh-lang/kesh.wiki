Some more or less loose ideas to be considerated at a later time.

## Nim style naming rules

[Like Nim](https://narimiran.github.io/nim-basics/#_variable_declaration), extend [na's naming rules](https://github.com/kesh-lang/na#names) to also support camelCase.

Unlike Nim, have all names be case insensitive, no special exception for the first character.

```lua
hello-world
hello_world
HELLO_WORLD
helloWorld
HelloWorld
```

When transpiled to ECMAScript, the name should adhere to the idiomatic [camelCase](https://en.wikipedia.org/wiki/Letter_case#Camel_case) by default (a project's config file could override this).

However, that means a single word lowercased name (`helloworld`) can't be evaluated as identical to the variants above, as it must be possible to separate the words. Also, uppercase abbreviations within names would lose their case, e.g. `encode-uri` would become `encodeUri` instead of `encodeURI`.

The compiler would need a lookup table of normalized names in ECMAScript, e.g. `encode-uri-component` meaning `encodeURIComponent()` instead of the incorrect `encodeUriComponent()`. The same goes for class names starting with an uppercase letter, like `Error`, `Date`, `Math`, etc.

External JavaScript/TypeScript code would also have similar issues.

When importing incompatible names from a non-kesh module, one could rename it using a string to pick exported values.

```lua
import ['RouterLink' as router-link]: 'vue-router'
```

For direct field access on objects, one could similarly use a string.

```lua
import vue-router: 'vue-router'

router-link: vue-router.'RouterLink'
```

Would it be worth it?

## Integers

Add an `#int` type as a subtype of `#number`, something along the lines of [this solution](https://spin.atomicobject.com/2018/11/05/using-an-int-type-in-typescript/).

`/` division of two `#int`s will of course result in a `#number` (a float). The `div` operator provides integer division.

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

Testing for an `#int` is (in ECMAScript) `typeof x === 'number' && x % 1 === 0`, and converting to an `#int` is `Number.parseInt(x)`.

`#bigint` should of course also be supported.