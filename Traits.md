Traits define what the function or member the object needs to have.

```
trait Sortable
{
    fn operator<(const Self&) -> bool;
}
```

`Self` indicates the type of the object which implement the trait. Using `[[trait]]` to indicate that this class will implement the trait.

```
[[Sortable]]
class Complex{
public:
    fn operator<(const Complex& rhs) -> bool
    {
        if(a_ == rhs.a_)
        {
            return b_ < rhs.b_;
        }
        return a_ < rhs.a_;
    }
private:
    i32 a_, b_;
}
```

And then you can declare the function like

```
fn compare(const Sortable& a,const Sortable& b) -> bool
{
    return a < b;
}
```

When you invoke this function, the compiler will check whether the arguments satisfy the trait and then produce new code for this invocation just like what template will do. But in this case, a and b will be Sortable, but may not be the same Sortable(a is int and b is double, for example). If you want them to be the same, you need

```
<Sortable T>
fn compare(const T& a,const T& b)
{
    return a < b;
}
```

And more complicated

```
<Any T>
fn sort(T& arr) -> void
    where T: Iterable, T::value_type: Sortable
{}
```

You can also use traits to implement dynamic polymorphism.

```
ptr<Trait> p = Impl::new();
```