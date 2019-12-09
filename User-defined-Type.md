Basic usage:

```
class C
{
public:
    C(){}   //constructor
    ~C(){}  //destructor

    fn func() -> void
    {
    }

private:
    i32 p;
}
```

Almost the same as C++, but no ';' at the end and the syntax like `class C {...} a` which where create a variable named `a` which type is `C` in C++ will be invalid now.