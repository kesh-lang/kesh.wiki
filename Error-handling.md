Exploration of error handling, inspired by [vlang](https://github.com/vlang/v/blob/master/doc/docs.md#optionresult-types-and-error-handling), using error recovery operator `?!`.

```lua
-- function possibly returning an error
get-user: (id: #number) -> !#user  -- equivalent to #user | #error
    db.get(table: 'user', id) ? error "User { id } not found"
    -- returns an #error if db.get() returns #nothing

-- default value
user: get-user(7) ?! default-user

-- propagate error (early return)
user: get-user(7) ?! as err { return error('Loading failed', [cause: err]) }

-- pattern matching of error
user: get-user(7) ?! match err
    #db-error(err) -> return err
    _ -> default-user
```
