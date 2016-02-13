`Id` is the simplest `Monad`.

```scala
case class Id[+A](run: A) {
  def map(f: A => B): Id[B] = Id.map(this)(f)
  def ap(f: Id[A => B]): Id[B] = Id.ap(this)
  def flatMap(f: A => Id[B]): Id[B] = Id.bind(this)(f)
}

object Id extends Monad[Id] {
  def apply[A](a: A): Id[A] = point(a)

  // Defining `point` and `bind` gives
  // us `map` and `ap` "for free".
  def point[A](a: A): Id[A] = Id(a)

  def bind[A](ma: Id[A])(f: A => M[B]): M[B] =
    f(ma.run)
}
```

Note that Scalaz doesn't even define an `Id` wrapper but simply deals with

```scala
type Id[+A] = A
```

`Id` isn't terribly interesting by itself but you can use it as a starting point for monadic code and then change the `Monad` being used to add in extra effects.

```scala
import scalaz.Apply
import scalaz.Id.Id
immport scalaz.Monad
import scalaz.std.option._
import scalaz.syntax.std.option._

def addFour[M[_]: Monad](ma: M[Int], mb: M[Int], mc: M[Int], md: M[Int]): M[Int] =
  Apply[M].apply4(ma, mb, mc, md)(addFour)

addFourM[Id](1, 2, 3, 4)  // Id[Int] = 10
addFourM(1.some, 2.some, 3.some, 4.some)  // Option[Int] = Option[10]
```