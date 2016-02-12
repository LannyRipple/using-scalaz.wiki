`Monoid`s are everywhere.

Pretty much any time you want to take two values of a type and combine them into a single value of the type you are probably looking at a `Monoid` (but definitely a `Semigroup`).  Ok.  Let's get that out of the way first.

```scala
trait Semigroup[A] {
  def append(f1: A, f2: => A): A
}
```

Sometimes you don't need a full `Monoid` so just working with `append` is enough.