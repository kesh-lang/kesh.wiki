**kesh** is what JavaScript (Mocha) might have looked like if it was designed today, without its historical baggage.

```lua
[features]: import 'javascript'
[type-system]: import 'typescript'
extensions: import './extensions.kesh'

good-parts: features.filter (part: #feature) -> part.good = true

kesh: essence(good-parts) + essence(type-system) + extensions
```

<sub>Note: This is a work in progress. Nothing is written in stone.</sub>

## Values

Values are immutable by default.

## Expressions

Everything is an expression, except for declarations.

## Declarations

Values may be [named](https://github.com/kesh-lang/na#names) with `:`.

```lua
answer: 42
```

Here, the name `answer` is [defined](https://en.wikipedia.org/wiki/Name_binding) as the value `42`, a constant rather than a variable ([single assignment](https://en.wikipedia.org/wiki/Assignment_(computer_science)#Single_assignment)).

Naming is not an expression but a [declaration](https://en.wikipedia.org/wiki/Declaration_(computer_programming)). Names are declared within [blocks](#blocks), [tuples](#tuples) and [collections](#collections).

It _is_ possible to redefine a name, but this is [opt-in](https://github.com/kesh-lang/kesh/wiki/Extensions#mutation) and explicit.

## Blocks

A block is a sequence of declarations and expressions, in that order, with lexical scoping and shadowing of names.

It is itself an expression that evaluates to the value of its last evaluated expression.

```lua
{
    a: 20
    b: 22
    a + b
}
--> #number 42
```

For example, a block can be used to produce a value inside a temporary local scope.

```lua
a: 1
answer: { a: 20, b: 22, a + b }

a       --> #number 1
b       --> b is not defined (in this scope)
answer  --> #number 42
```

The outermost scope is always a block. The example above is a block that evaluates to `42`.

Blocks are used for [text interpolation](#interpolation), [computed keys](#computed-keys), [field access](#field-access), [functions](#functions), [modules](#modules) and wherever compound declarations or inline expressions are needed.

### Without brackets

Blocks can be written without brackets, using [significant indentation](https://en.wikipedia.org/wiki/Off-side_rule) instead.

```lua
answer:
    a: 20
    b: 22
    a + b

answer  --> #number 42
```

## Primitive data types

There are four primitive data types:

- [`#truth`](https://github.com/kesh-lang/na#truth) (boolean)
- [`#number`](https://github.com/kesh-lang/na#number) (float64)
- [`#text`](#text) (string)
- [`#symbol`](#symbol)

Truth and number values are as described in [na](https://github.com/kesh-lang/na#primitive-values), except that numbers are [IEEE 754 double-precision 64-bit floating-point](https://en.wikipedia.org/wiki/Floating-point_arithmetic#IEEE_754:_floating_point_in_modern_computers) values due to the underlying ECMAScript runtime.

Primitive data types have [value semantics](https://en.wikipedia.org/wiki/Value_semantics).

### Text

Single-quoted text literals produce verbatim text values.

Double-quoted text literals support escape sequences and [interpolation](#interpolation).

```lua
single: 'a "verbatim" text'
double: "an \"escaped\" text"
```

#### Interpolation

Interpolation is simply inline expressions ([blocks](#blocks)) evaluated within a double-quoted text literal.

```lua
answer: "The answer is { 20 + 22 }"  --> #text "The answer is 42"
greeting: "Hey, { name }!"           --> #text "Hey, Joe!"
```

#### Tagged

Text literals may be [tagged](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates) with a [function](#functions).

For example, the function `raw` may be used to create a text with interpolation but without escape sequences.

```python
path: raw"C:\Users\{ username }\Documents"
```

See also [embedded languages](#embedded-languages) and [regular expressions](#regular-expressions).

#### Multiline

Multiline single- and double-quoted text literals follow the same rules as [Julia's triple-quoted string literals](https://docs.julialang.org/en/v1/manual/strings/#Triple-Quoted-String-Literals).

```lua
hello: '''Hello,
          world!'''
--> #text "Hello,\nworld!"
```

### Symbol

[Symbols](https://en.wikipedia.org/wiki/Symbol_(programming)) are human-readable values that are guaranteed to be unique. Symbols are either global or secret.

The naming rules of global symbols are the same as for [names](#declarations). Secret symbols may be given a text description.

```lua
global: $cool
secret: $('unique, non-global symbol')  -- can only be referenced by the name it is assigned to
```

Symbols may be used as [hidden fields](#hidden-fields) of collections.

## Composite data types

There are two fundamental composite data types:

- [Tuples](#tuples)
- [Collections](#collections)

### Tuples

Tuple is <!--a [simple yet very versatile data structure](https://gist.github.com/joakim/8321a381e3fbdc2cdb7680121de23555)-->the most basic data structure.

A tuple of one value evaluates to that value. An empty tuple evaluates to the unit type [`#none`](#nothing).

```lua
something: (42)  --> #number 42
nothing: ()      --> #none
```

A tuple of 2+ values is the grouping of those values. <!--The values may be [named](#declarations).-->

<!--If no name is specified, and the value is provided by an identifier, that identifier's name is used as the value's name.-->

<!--
```lua
lat: 51.9972
coordinates: (lat, lon: -0.7419)
-- #tuple (lat: 51.9972, lon: -0.7419)
```
-->

```lua
lat: 51.9972
lon: -0.7419
coordinates: (lat, lon)  --> #tuple (51.9972, -0.7419)
```

A tuple is 0-indexed. Its values are accessed using [dot notation](#field-access)<!--, either by index or by name-->.

<!--
```lua
coordinates.0    -- #number 51.9972
coordinates.lat  -- #number 51.9972
coordinates.1    -- #number -0.7419
coordinates.lon  -- #number -0.7419
```

As the example shows, a tuple can be _both_ linear and associative at the same time.
-->

```lua
coordinates.0    --> #number 51.9972
coordinates.1    --> #number -0.7419
```

Tuples are used for the basic grouping of values, [nesting](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Grouping) of expressions, [function](#functions) parameter definitions and arguments, [multiple return values](#multiple-return-values), the [unit type](#nothing) and more.

Due to the underlying ECMAScript runtime, tuples are reference types. [Ideally](https://github.com/tc39/proposal-record-tuple), they would have [value semantics](https://en.wikipedia.org/wiki/Value_semantics).

### Collections

Collections represent various data structures with keyed/indexed values.

<!-- The default type of collection is [object](#objects). -->

The `[ ]` literal creates a [plain collection](https://gist.github.com/joakim/78c8c3596f3b00cbac8da2eb22257c03) of values. Each value is either keyed or implicitly 0-indexed.

```lua
keyed:    [answer: 42]          --> #collection [ answer: 42 ]
indexed:  [1, 2, 3]             --> #collection [ 1, 2, 3 ]
mixed:    [1, 2, 3, length: 3]  --> #collection [ 1, 2, 3, length: 3 ]
```

Its keys may be [names](https://github.com/kesh-lang/na#names), whole [`#number`](https://github.com/kesh-lang/na#number)s, [`#text`](#text)s or [`#symbol`](#symbol)s. Its values may be of any type.

If no key is specified and the value is provided by an identifier, that identifier's name will be used as the value's key.

```lua
answer: 42
keyed: [answer]  --> #collection [ answer: 42 ]
```

If the identifier is provided as a [tuple](#tuples), it will evaluate to its value.

```lua
indexed: [(answer)]  --> #collection [ 42 ]
```

Due to the underlying ECMAScript runtime, name and number keys are evaluated and stored in memory as `#text`.

`[ ]` can also represent more advanced data structures, such as ECMAScript's [object](#objects), [array](#arrays), [set, map and more](#other-collection-types).

<!--Unlike tuple values, individual collection values must be _either_ associative or linear. Collections are reference types.-->

<!--In **kesh**, even [the unit type](#nothing) is a collection.-->

#### Objects

Objects are equivalent to ECMAScript's [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object).

```lua
ada: object[name: 'Ada', age: 27]
joe: object[name: 'Joe', age: 27]
```

Objects inherit all its familiar prototype methods.

```lua
ada.to-string()
--> #text "[object Object]"
```

As in ECMAScript, [primitive values](#primitive-data-types) are automatically [boxed](https://en.wikipedia.org/wiki/Object_type_(object-oriented_programming)#Autoboxing) as objects when needed, and even [functions](#functions) are (also) objects.

#### Arrays

Arrays are equivalent to ECMAScript's [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

As in ECMAScript, an array is an object whose values are implicitly assigned 0-indexed numeric keys.

```lua
people: array[ada, joe]
-- > #array [ #object [ … ], #object [ … ] ]
```

Unlike plain collections and objects, values provided by identifiers will not create keys of those names.

Arrays inherit all the familiar prototype methods from ECMAScript's `Array`.

```lua
people.index-of ada
--> #number 0
```

#### Other collection types

All of ECMAScript's collection types are supported – [indexed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Indexed_collections) and [keyed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Keyed_collections).

```lua
players: set[]
players.add ada
players.add joe

score: map[
    (ada, 22)
    (joe, 20)  -- (key, value) where the key can be of any type
]
```

#### Delegation

As a prototype-based language, inheritance is achieved with [delegation](https://en.wikipedia.org/wiki/Delegation_(object-oriented_programming)) (single, [differential](https://en.wikipedia.org/wiki/Differential_inheritance) inheritance).

Delegation is done by applying an existing collection to a collection literal, just like [function application](#application).

```lua
primate: [
    tail: true
]
--> #collection [ tail: true ]

human: primate [  -- delegation
    tail: false   -- overridden value
    walks: true
    talks: true
]
--> #collection [ tail: false, talks: true, walks: true ]

joe: human [
    name: 'Joe'
]
--> #collection [ name: "Joe", tail: false, talks: true, walks: true ]
```

Conceptually, a collection is (also) a function taking a collection, returning a copy of it with itself applied as prototype.

#### Composition

An alternative is to use [composition](https://en.wikipedia.org/wiki/Composition_over_inheritance) within a [factory](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)) [function](#functions).

This technique doesn't use prototypal inheritance, and allows fine grained control over private and public fields.

```lua
new-person: (options) ->
    [name]: options           -- private field (unpacked from options)
    human: new-human options  -- private field (composition)
    
    say: (words) ->
        human.speak("{ name } says: { words }")  -- no "this" needed
    
    [name, say]  -- public fields returned from function

joe: new-person [
    name: 'Joe'
]

joe
--> #collection [ name: "Joe", say: (words) -> { … } ]

joe.say("Hi!")
--> #text "Joe says: Hi!"
```

#### Concatenation

Another alternative is [concatenation](https://en.wikipedia.org/wiki/Prototype-based_programming#Concatenation) of collections.

This is achieved by using the [spread operator](#spread-and-rest) to copy all enumerable fields from an existing collection.

```lua
joe: [
    primate...
    human...
    name: 'Joe'
]
```

Similarly, updated versions of a collection may be created by concatenating values onto the existing collection.

```lua
joe-updated: [joe..., name: 'Joey']
```

```lua
people-updated: array[people..., jane]
```

#### Hidden fields

Using a [symbol](#symbol) as a field's key will make the field [non-enumerable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Enumerability_and_ownership_of_properties).

```lua
person: object[
    name: 'Joe'
    $cool: true
]
--> #object [ name: "Joe", $cool: true ]

keys person
--> #array [ "name" ]
```

It is still accessible by [dot notation](#field-access).

```lua
person.$cool
--> #truth true
```

#### Computed keys

Collection keys can be specified as an expression by using a 1-tuple (or inline block).

This allows secret [symbols](#symbol) to be used as keys. To [access](#field-access) the field, the identifier holding the symbol must be in scope.

```lua
secret: $('hidden talent')  -- secret symbol

person: object[
    name: 'Joe'
    (secret): 'I can moonwalk!'
]
```

### Field access

A tuple or a collection's values may be accessed using the `.` operator.

```lua
people.0  -- number (index)
--> #object [ name: "Joe", age: 27 ]

person.name  -- name
--> #text "Joe"

person.$cool  -- global symbol
--> #truth true
```

Fields may also be accessed similar to function application. After all, field access _is_ essentially a getter function.

```lua
person.('full name')  -- text
--> #text "Joe Doe"

person.(secret)  -- secret symbol
--> #text "I can moonwalk!"
```

The bottom prototype is the unit type [`#none`](#nothing), a collection that only ever returns itself.

Accessing a missing field will therefore not produce an error, but always return `#none`.

```lua
person.foo.bar
--> #none
```

### Unpacking

[Tuples](#tuples) and [collections](#collections) may be [unpacked](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment), with support for the [rest operator](#spread-and-rest).

Tuples are unpacked by index.

```lua
(name, age): ('Joe', 27)
```

Objects are typically unpacked by keys.

```lua
[name, age, ...rest]: person
```

In fact, any collection may be unpacked by keys using `[ ]`.

```lua
[length]: array[joe, ada]
length  --> #number 2
```

Similarly, any [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) collection may be unpacked by iteration using `< >`.

```lua
<first, ...rest>: 'Hey'
```

Arrays are typically unpacked by iteration (that is, by index).

```lua
<head, ...tail>: [1, 2, 3]
```

Collection keys may be renamed with the `as` [rename operator](#rename).

```lua
['full name' as name]: person
```

A default value may be provided with the `?` [existential operator](#existential).

```lua
[age ? 0]: person
```

## Functions

Functions are first-class citizens with closure.

All functions have an arity of 1. That single parameter/argument can of course be a [tuple](#tuples) of zero or multiple values.

```lua
sum: (a, b) -> a + b
```

The definition of a function's parameter(s) is the [unpacking](#unpacking) of a tuple or a collection (arguments).

The function's body is an expression, either inline or a [block](#blocks).

```lua
greet: [name, age] ->
    name: name if age > 12 else 'kid'
    "Hey, { name }!"
```

Functions are equivalent to ECMAScript's [arrow functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions). See also [methods](#methods).

### Application

A function is applied to its argument, which can be a tuple of values.

```lua
sum(20, 22)  -- equivalent to: sum (20, 22)
--> #number 42
```

The argument could also be a previously declared tuple.

```lua
numbers: (20, 22)

sum numbers
--> #number 42
```

Because a 1-tuple is equivalent to its value, a function may be applied to a single value without the use of parens.

```lua
joe: [name: 'Joe', age: 27]

greet joe  -- equivalent to: greet(joe)
--> #text "Hey, Joe!"
```

Function application is right associative.

```lua
print greet joe  -- equivalent to: print(greet(joe))
```

Functions are not [hoisted](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function#function_declaration_hoisting). A function cannot be used before it is defined, logically enough.

#### Of tuples

Because a function's arguments are [unpacked](#unpacking), it can't receive a tuple _as a tuple_.

To receive its values as one argument, a workaround is to first [convert](#type-conversion) the tuple to an array.

```lua
print (1, 2, 3)         --> #text "1 2 3"
print #array (1, 2, 3)  --> #array [1, 2, 3]
```

### Methods

[`this`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this) is an [intricate](https://dmitripavlutin.com/gentle-explanation-of-this-in-javascript/) feature of ECMAScript methods that often leads to binding issues. In **kesh**, `this` is not a problem.

A method is a field that is a function that is bound to its collection. Within this function, `@` references the bound collection and `@foo` references the field named `foo` of the bound collection (equivalent to `this` and `this.foo` in ECMASCript).

```lua
byron: [
    name: 'Lord Byron'
    speak(): "Hi, my name is { @name }!"
]
```

Unlike ECMAScript, if a method is later detached from its collection, it will still be bound to it.

```lua
speak: byron.speak  -- speak is bound to byron
speak()
--> #text "Hi, my name is Lord Byron!"
```

A method inherited through [prototypal delegation](#delegation) is bound to the new collection.

```lua
ada: byron [name: 'Ada']  -- ada inherits speak from byron
speak: ada.speak          -- speak is bound to ada, not byron
speak()
--> #text "Hi, my name is Ada!"
```

Methods are also collections having [`apply`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply), [`call`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call) and [`bind`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) methods.

```lua
byron.speak.apply [name: 'Ada']
--> #text "Hi, my name is Ada!"
```

All code is evaluated in [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode), so `@` never evaluates to [`global`](https://github.com/kesh-lang/kesh/wiki/Extensions#globals), even if a function references `@` without being attached a collection. The compiler should raise a warning in that case, as `@` would be [undefined](https://github.com/kesh-lang/kesh/wiki/Documentation#nothing).

### Multiple return values

A function may return multiple values by simply returning a tuple.

<!--(sum: a + b, diff: a - b)-->

```lua
sum-diff: (a, b) -> (a + b, a - b)

(sum, diff): sum-diff(100, 42)
sum   --> #number 142
diff  --> #number 58
```

### Variadic functions

[Variadic functions](https://en.wikipedia.org/wiki/Variadic_function) are possible with the [rest operator](#spread-and-rest).

```lua
sum: (...numbers) ->
    numbers.reduce (acc, num) -> acc + num

sum(1, 2, 3, 4)
--> #number 10
```

Due to the underlying ECMAScript runtime, the rest operator returns an array, not a tuple. Which can be handy.

### Side-effecting functions

Functions that perform [side effects](https://en.wikipedia.org/wiki/Side_effect_(computer_science)) are defined with `\->`.

```lua
big-red-button: () \-> missile.launch()
```

A side-effecting function will return `#none` instead of implicitly returning its last evaluated expression.

The `return` statement from the [`return`](https://github.com/kesh-lang/kesh/wiki/Extensions#return) extension may however be used to return a value.

### Decorators

Like [Python's decorators](https://en.wikipedia.org/wiki/Python_syntax_and_semantics#Decorators), only without special syntax. They're simply (factory) functions applied to values.

```lua
invincible: (collection) ->
    collection [name: 'invincible']         -- delegation

favorite-color: (color) -> (collection) ->  -- currying
    [collection..., color]                  -- concatentation
```

```lua
black-knight: invincible favorite-color('blue') [
    name: 'The Black Knight'
    color: 'black'
    speak(): "I'm { this.name }!"
]

black-knight.color
--> #text "blue"

black-knight.speak()
--> #text "I'm invincible!"
```

## Conditionals

Conditionals are either a traditional `if…(then)…else…` construct or the more concise ternary `…if…else…` operator.

`then` is only required for the inline form of the traditional construct, which doesn't allow nesting, only `else if`.

```lua
traditional: if age < 13
    'kid'
else if age < 20
    'teenager'
else
    'adult'

inline: if age < 13 then 'kid' else if age < 20 then 'teenager' else 'adult'

ternary: 'kid' if age < 13 else 'teenager' if age < 20 else 'adult'
```

The condition must evaluate to a `#truth` value, there's no implicit [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy).

The [coercion](#coercion) and [existential](#existential) operators help with this.

## Operators

### Equality

Using `:` for naming means that `=` is free to be used as the equality operator, which [makes sense](https://en.wikipedia.org/wiki/Assignment_(computer_science)#Assignment_versus_equality).

`=` represents strict equality, where both operands must be of the same type. `/=` (`≠`) represents strict inequality.

```lua
answer = 42    --> #truth true (strict equality)
answer ≠ '42'  --> #truth true (strict inequality)
```

Similarly, `~=` represents loose equality, and `~/=` (`~≠`) loose inequality, with automatic type [coercion](#coercion) of operands.

```lua
answer ~= '42'  --> #truth true (loose equality)
answer ~≠ '42'  --> #truth false (loose inequality)
```

### Logical

Logical operators use words.

```lua
not true
true and false
true or false
```

Operands must evaluate to a `#truth` value, there's no implicit [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)/[falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy).

The [coercion](#coercion) and [existential](#existential) operators help with this.

### Coercion

The coercion operator `~` coerces its operand to a `#truth` value.

It evaluates to `true` if its operand is [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) and `false` if it is [falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy).

```lua
collection: []

print "It is { 'truthy' if ~collection else 'falsy' }"
--> #text "It is truthy"
```

### Existential

The existential operator `?` can be used as a unary operator or as a binary operator.

As a trailing unary operator, it evaluates to `false` if its operand is `#none` and `true` for any other value.

```lua
if page.title? and page.author?
    -- page has title and author
```

As a binary operator, it functions as the [nullish coalescing operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_operator), evaluating to the right operand if the left is `#none`.

```lua
title: page.title ? 'Default title'
```

This is logically equivalent to:

```lua
title: page.title if page.title? else 'Default title'
```

### Spread and rest

`...` is used for both [spread](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) and [rest](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) operators. Unlike ECMAScript, the spread operator must appear _after_ the identifier.

```lua
spread: [items..., item]
rest: (...arguments) -> print arguments
```

Due to the underlying ECMAScript runtime, the spread operator produces a shallow copy only.

### Rename

The `as` operator renames a key when unpacking.

```lua
[age as years-old]: ada
```

It is also used by some [extensions](https://github.com/kesh-lang/kesh/wiki/Extensions), with similar semantics.

### Arithmetic

Arithmetic operators require that both operands are of the type `#number`.

```lua
4 + '2'          --> a type error, not "42"
4 + #number '2'  --> #number 6
```

Text should be concatenated using [interpolation](#interpolation).

In addition to the standard arithmetic operators `+`, `-`, `/` and `*`, **kesh** also has the following:

- `div` for integer division (floored division)
- `mod` for modulo (floored division, same sign as divisor)
- `rem` for [remainder](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Remainder) (truncated division, same sign as dividend)
- `pow` for [exponentiation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Exponentiation)

### Range

The range operator `..` creates an inclusive or infinite range of numbers or characters.

```lua
numbers: 1..7
letters: 'a'..'z'
```

```lua
infinite-numbers: 1..
infinite-unicode-characters: 'À'..
```

When a finite range is wrapped in a collection literal, it creates a collection having those values.

```lua
numbers: [0..9]
characters: set['a'..'f']
```

### Introspection

`inherits` tests whether collection A has collection B somewhere in its [prototype chain](#delegation).

```lua
joe inherits primate
--> #truth true
```

`is-a` tests whether collection A's prototype is collection B.

```lua
joe is-a human
--> #truth true
```

`is` and `isnt` test whether a value is of a runtime type.

```lua
answer: 42

answer is #number  --> #truth true
answer isnt #text  --> #truth true
```

`has` tests whether a collection has a value.

```lua
people has joe   -- array
--> #truth true

players has ada  -- set
--> #truth true

ada has 'name'   -- object
--> #truth true
```

## Helper functions

### `print`

An alias for the active runtime's output function. Usually, this is `console.log`.

A simple [Hello World](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) program is therefore:

```lua
print 'Hello, world!'
```

### `type`

Returns the runtime type of the evaluated operand as `#text`, equivalent to ECMAScript's [`typeof`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/typeof) operator.

```lua
type answer
--> #text "number"
```

When used in a type context, it returns the compile time type, equivalent to TypeScript's [`typeof`](https://www.typescriptlang.org/docs/handbook/2/typeof-types.html) operator.

```lua
verify: (x) -> x = 42
#return: #ReturnType(type verify)  -- #truth
```

### `keys`

Returns an array of a collection's own enumerable keys as `#text`.

```lua
keys joe
--> #array [ 'name' ]
```

If the second argument is `true`, it also returns any inherited enumerable keys.

```lua
keys(joe, true)
--> #array [ 'name', 'tail', 'talks', 'walks' ]
```

When used in a type context, it is equivalent to TypeScript's [`keyof`](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html) operator.

```lua
#person: [name: #text, age: #number]
#keys: keys #person  -- "name" | "age"
```

### `values`

Returns a collection's own enumerable values as an array.

```lua
values joe
--> #array [ "Joe" ]
```

If the second argument is `true`, it also returns any inherited enumerable values.

```lua
values(joe, true)
--> #array [ "Joe", false, true, true ]
```

### `fields`

Returns a collection's own enumerable fields as an array of `(key, value)` tuples.

```lua
fields joe
--> #array [ ("name", "Joe") ]
```

If the second argument is `true`, it also returns any inherited enumerable fields.

```lua
fields(joe, true)
--> #array [ ("name", "Joe"), ("tail", false), ("talks", true), ("walks", true) ]
```

### `copy`

Creates a shallow copy of a collection.

```lua
joe2: copy joe
```

If the second argument is `true`, it retains the prototype chain.

```lua
joe2: copy(joe, true)

joe2 is-a human
--> #truth true
```

### `clone`

Creates a [structured clone](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone) of a collection (a deep copy).

```lua
joe2: clone joe
```

If the second argument is `true`, it also copies the prototype chain.

```lua
joe2: clone(joe, true)

joe2 is-a human
--> #truth true
```

## Type system

**kesh** builds on TypeScript's gradual, inferred, structural type system, with some differences.

### Type definition

**kesh** only has types, denoted by a leading `#`.

Unlike TypeScript's interfaces, types are immutable and can not be extended.

```lua
#string: #text                         -- alias

#point: (#number, #number)             -- tuple

#colorful: [color: #text]              -- object
#circle: [radius: #number]
#colorful-circle: #colorful & #circle  -- intersection

#texts:  #text[]                       -- array, alternatively #array(#text)
#result: #text | #texts                -- union

#greet: (#text) -> #text               -- function

#players: #set(#player)                -- set
#scores: #map(#player, #number)        -- map
```

#### Collection types

Collection types may be used as prototypes, as they are at the same time type definitions and actual collections for delegation.

Syntactically, [delegation](#delegation) to a collection type is the same as [conversion](#type-conversion) of runtime types.

Conceptually, a collection type is (also) a function taking a collection and applying itself as its prototype. Any literal fields of the collection type is thus inherited through prototypal delegation.

Fields may be marked as optional using the [existential](#existential) operator `?`, defaulting to [`#none`](#nothing).

Alternatively, optional fields may use a trailing existential operator to provide a default value that's compatible with its type.

```lua
#primate: [                    -- definition
    tail: #truth               -- type
    name?: #text               -- type (optional field, defaulting to #none)
]

#human: #primate [             -- delegation
    tail: false                -- literal
    name: #text ? 'Anonymous'  -- type (optional field with a default value)
]

joe: #human [                  -- delegation
    name: 'Joe'                -- literal
]

joe.tail
--> #truth false

joe is-a #human
--> #truth true

joe inherits #primate
--> #truth true
```

An [index signature](https://www.typescriptlang.org/docs/handbook/2/objects.html#index-signatures) is defined using a valid type as the key.

```lua
#texts-and-numbers: [
    #text: #text | #number
    length: #number
    name: #text
]
```

### Type annotation

The type of a name may be declared in advance.

```lua
name: #text

-- …

name: 'Ada'
```

As in TypeScript, the name cannot be referenced before it has been assigned a value.

### Protocols

A collection type can also be a [protocol](https://en.wikipedia.org/wiki/Protocol_(object-oriented_programming)).

```lua
#walker-talker: [
    walk: (#number) -> #text
    talk: (#text) -> #text
]
```

### Generics

Generics work just like in TypeScript.

```lua
#box<#type>: [
    contents: #type
]

number: #box<#number>: [
    contents: 42
]

text: #box<#text>: [
    contents: 'hello'
]

#identity<#type>: (#type) -> #type
identity: <#type>(x: #type) -> #type { x }
number-id: #identity<#number>: identity

number-id 42  --> #number 42
```

### Special types

- `#dynamic`
- `#some`
- `#none`
- `#never`

`#dynamic` is equivalent to TypeScript's `any`, disabling type checking. It is discouraged, though necessary in some situations.

`#some` is the [top type](https://en.wikipedia.org/wiki/Top_type), equivalent to TypeScript's `unknown`, which is a type-safe version of TypeScript's `any`.

`#none` is the [unit type](https://en.wikipedia.org/wiki/Unit_type), conceptually a [special collection](https://gist.github.com/joakim/dd598d9c6b783cd7641100bc70215e68) that only ever returns itself.

`#never` is the [bottom type](https://en.wikipedia.org/wiki/Bottom_type), equivalent to TypeScript's `never`.

### Type conversion

When used as a [function](#functions), runtime data types perform type conversion.

```lua
truth:   #truth 42     --> #truth true
number:  #number '42'  --> #number 42
text:    #text 42      --> #text "42"
symbol:  #symbol 42    --> #symbol $("42")
tuple:   #tuple 42     --> #number 42
array:   #array 42     --> #array [ 42 ]
```

## Modules

A file is a module is a [block](#blocks).

### Exports

Because it is a block, the last evaluated expression of a file is the module's exported value.

To prevent exporting of values by accident, the IDE should highlight a module's last expression.

By convention, the last line is an [object](#objects) of values to export.

```lua
-- file: deep-thought.kesh
answer: 42
respond: () -> print answer

now: temporal.now.plain-date-time-ISO()
duration: temporal.duration.from [years: 7500000] -- 7.5 million years
timeout: duration.total [unit: 'millisecond', relative-to: now]

ask: (question: #text) -> set-timeout(respond, timeout)

[ask]  -- exported
```

Default exports are [considered harmful](https://javascript.info/import-export#a-word-against-default-exports), but can be named explicitly if needed.

```lua
[ask, default: answer]
```

### Imports

The `import` function statically [import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)s another module's exported values.

```lua
merge: import 'lodash.merge'
```

Exported objects may be [unpacked](#unpacking) upon import.

```lua
-- file: asker.kesh
[ask]: import 'deep-thought.kesh'

ask 'What is the answer to the ultimate question of life, the universe, and everything?'

-- 7.5 million years later…
--> #number 42
```

Any default export must be explicitly (re)named upon import.

```lua
[default as lodash]: import 'lodash'
```

## Embedded languages

Compiled programming languages can be embedded within **kesh** using backticks.

Tagged code literals (combined with [extensions](#extensions)) enable the embedding of other compiled programming languages.

### TypeScript

Untagged code literals are evaluated as TypeScript/JavaScript.

```lua
    ```
    let message: string = 'Hello, world!';
    ```
    
    print message
```

### Regular expressions

See the [regular expressions](https://github.com/kesh-lang/kesh/wiki/Extensions#regular-expressions) extension.

## Extensions

The language core is small by design. Any additional language features must be explicitly enabled using an [interpreter directive](https://en.wikipedia.org/wiki/Interpreter_directive) at the top of the file, specifying both the language version and any features to be enabled or disabled.

```lua
kesh 2021 standard
```

Tying the source code to a specific version enables the language to evolve without risk of breaking backward compatibility. Legacy source code is guaranteed to always run as expected, using the specified version of the language.

The directive may also take the form of a [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)), using `/usr/bin/env` to resolve the `kesh` executable.

```lua
#!/usr/bin/env kesh 2021 standard
```

This serves two purposes, as the file can now be easily made executable on *nix systems.

Alternatively, a configuration file may specify the project-wide language version and features.

Some possible extensions are explored in [Extensions](https://github.com/kesh-lang/kesh/wiki/Extensions).

## Reserved names

List of reserved names in **kesh**:

- 

_Any_ keyword may be used as a name, also within blocks. The keyword will no longer be available within that scope.

The IDE or compiler may raise a warning when using a keyword as a name.

## Comments

```lua
-- this is a line comment
```

IDE/compiler warnings may be silenced using a `hush` comment.

```lua
noisy code  -- hush
```

The debugger may be invoked with a `debug` comment.

```lua
problematic code  -- debug
```