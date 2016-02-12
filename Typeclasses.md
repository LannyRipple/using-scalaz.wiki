Scala has traits.  These were like (pre Java 8); are now almost exactly like (post Java 8) Java Interfaces.  Scala will let you use type parameters in interfaces and so you can make traits such as

```scala
trait Semigroup[A] {
  def append(f1: A, f2: => A): A
}

trait Monoid[A] extends Semigroup[A] {
  def zero: A
}
```

So now we could make a helper object that appends `String` for example.

```scala
object StringMonoid extends Monoid[String] {
  def zero: String = ""

  def append(f1: String, f2: => String): String = s"$f1$f2"
}
```

We could then pass this helper object around to any def that needed it.   But Scala also has `implicit` values which the compiler can hand to a def that needs them.  So we might ask for the `implicit` `Monoid` of some type we are working on to get the helper automatically.

```scala
def addem[A](f1: A, f2: A)(implicit m: Monoid[A]): A = m.append(f1, f2)

implicit val imp: Monoid[String] = StringMonoid
addem("Hello", "World")
```

When a type is used implicitly like this to provide a helper it's called a "Typeclass".  Libraries like Scalaz provide a wide range of useful Typeclasses to make your life easier.