`List` provides the context of a superimposed value.  Yeah, I know.  An example will help.

```scala
// A value that is "near" 6
val nearSix = List(5,6,7)

// A value that is "near" 3
val nearThree = List(2,3,4)

val multM(as: List[Int], bs: List[Int]) =
  for {
    a <- as
    b <- bs
  } yield
    a * b

multM(nearSix, nearThree)
// List[Int] = List(10, 12, 14, 15, 18, 21, 20, 24, 28]
```

```scala
import scalaz.Apply
import scalaz.std.list._

// Same calculation using an Applicative List
Apply[List].apply2(nearSix, nearThree){_ * _}
```

List is a `Monad` that it's actually simpler to think about the data structure.  Your usecase and way of reasoning should be, "I'm going to iterate over the List's values and for each create another List.  Then I just want to `join` them all together."

Here's bind for `List`.

```scala
def bind[A,B](ma: List[A])(f: A => List[B]): List[B] =
  ma.foldLeft(List.newBuilder[B]){
    case (zs, a) =>
      zs ++= f(a)
  }.result()
```