Exploration of error handling, inspired by [vlang](https://github.com/vlang/v/blob/master/doc/docs.md#optionresult-types-and-error-handling), using error recovery operator `?!`.

```lua
-- function possibly returning an error
get-user: (id: #number) -> #user | #error
    db.get(table: 'user', id) ? Error "User { id } not found"
    -- returns an #error if db.get() returns #none

-- ignore error, fallback to a default value
user: get-user(7) ?! default-user

-- propagate error, return early
user: get-user(7) ?!
    return Error 'Loading failed'

-- even better, retain original error
user: get-user(7) ?! as cause
    return Error('Loading failed', [ cause ])
```
