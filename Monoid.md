`Monoid`s are everywhere.

Pretty much any time you want to take two values of a type and combine them into a single value of the type you are probably looking at a `Monoid` (but definitely a `Semigroup`).  Ok.  Let's get that out of the way first.

```scala
trait Semigroup[A] {
  def append(f1: A, f2: => A): A
}
```

Sometimes you don't need a full `Monoid` so just working with `append` is enough.

Now `Monoid` is a pretty trivial addition on top of `Semigroup`.

```scala
trait Monoid[A] extends Semigroup[A] {
  def zero: A
}
```

If you are pulling Scalaz into your project it's often a good idea to add `Monoid`s for any data structures you have where they make sense.  That will [open up](scalaz.syntax.semigroup) the `|+|` syntax for you.