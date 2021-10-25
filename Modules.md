```lua
import module: 'module.kesh'
import [foo]: 'module.kesh'
import [foo as alias]: 'module.kesh'
import [foo, bar]: 'module.kesh'
import 'module.kesh'
```

The `import` declaration can also import individual items from the [global](#global) object.

```lua
import JSON
import Promise
import Math
```
