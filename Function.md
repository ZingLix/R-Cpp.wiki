Function is similar to C++ but more powerful.

```
fn func() -> (i32, i32)
{
    // ...
    return a, b;
}

var i1, _ = func();
```

You can return multiple values and use `_` to ignore the one you don't want.

```
fn func() -> i32&
{
    i32 tmp = 56;
    return ref(tmp);
}

fn proto() -> (i32, Class&);
```

If you want to do type cast, you can do it where it will return or declare it at the function header. 

