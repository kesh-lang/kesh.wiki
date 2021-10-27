# Export

A module's last evaluated expression is implicitly exported. By convention, an object.

```lua
sum: (a, b) -> a + b
diff: (a, b) -> a - b

[sum, diff]
```

# Import

```lua
import module: 'module.kesh'
import [foo]: 'module.kesh'
import [foo as alias]: 'module.kesh'
import [foo, bar]: 'module.kesh'
import _: 'module.kesh'  -- for side effects
```

The `import` declaration can also import individual items from the [`global` object](https://developer.mozilla.org/en-US/docs/Glossary/Global_object).

```lua
import JSON
import [Promise, Math]
import document as doc
```
