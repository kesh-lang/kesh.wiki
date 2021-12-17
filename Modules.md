# Export

A module's last evaluated expression is implicitly exported. By convention, an object.

```lua
sum: (a, b) -> a + b
diff: (a, b) -> a - b

[sum, diff]
```

# Import

```lua
import module: 'module.ks'
import [foo]: 'module.ks'
import [foo as alias]: 'module.ks'
import [foo, bar]: 'module.ks'
import _: 'module.ks'  -- for side effects
```

The `import` declaration can also import individual items from the [`global` object](https://developer.mozilla.org/en-US/docs/Glossary/Global_object).

```lua
import JSON
import Math
import Promise
```

Or only specific fields from those.

```lua
import [abs, ceil]: Math
```
