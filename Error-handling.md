Exploration of error handling, inspired by [vlang](https://github.com/vlang/v/blob/master/doc/docs.md#optionresult-types-and-error-handling), using error recovery operator `?!`.

```lua
-- function possibly returning an error
get-user: (id: #number) -> !#user  -- equivalent to #user | #error
    db.get(table: 'user', id) ? Error "User { id } not found"
    -- returns an #error if db.get() returns #nothing

-- ignore error, fallback to default value
user: get-user(7) ?! default-user

-- propagate error, return early
user: get-user(7) ?! as (err) { return Error('Loading failed', [cause: err]) }
```
