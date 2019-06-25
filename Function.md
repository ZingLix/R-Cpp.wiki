Function is similar to C++ but more powerful.

```
fn func(){
    // ...
    return a, b;
}

var [i1, _] = func();
```

You may find such differences: 
- No need to indicate the type of return value, it will be automatic deduced
- Multiple return values, and you can use `_` to ignore the one you don't want

You can indicate the return value type if you want and it's necessary or you just want to declare the prototype of the function.

```
fn func() -> i32&
{
    i32 tmp = 56;
    return ref(tmp);
}

fn proto() -> [i32, Class&];
```

If you want to do type cast, you can do it where it will return or declare it at the function header. 

