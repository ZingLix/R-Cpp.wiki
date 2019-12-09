The standard library will provide many frequently-used data structure like `Arr`, `Vec`, `Map`, `Set`, `Pair`, `Set` and `Tuple`. And there will builtin syntax support to make them easier to use.

> unimplemented

|Syntax|Type|
|:---:|:---:|
|`[1,2,3]`|`Vec`|
|`{"key": value}`|`Pair`|
|`{"k1": v1, "k2": v2}`|`Map`|
|`{a, b}`|`Set`|
|`(a, b)`|`Tuple`|

So that `var arr=[1, 3]` will make `arr` a `Vec<i32>` initialized with two elements `1` and `3`. There might be ambiguous like `{"key": value}` can also be a `Map`, so you can use `Map<...> m = {...}` to make it a `Map`. `Arr<i32, 2> arr = [1,3]` also works.

With the support of traits, user-defined type can also benefit from this. For example, as long as `MyMap` satisfies `MapTrait`, you can use `MyMap m = {k1:v1, k2:v2}` to make the initialization progress easier.