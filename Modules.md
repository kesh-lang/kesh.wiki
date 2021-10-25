# Export

A module's last evaluated expression is implicitly exported.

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
import 'module.kesh'
```

The `import` declaration can also import individual items from the [global](https://github.com/kesh-lang/kesh/wiki/Extensions#globals) object.

```lua
import JSON
import Promise
import Math
```
