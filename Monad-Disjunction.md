`Disjunction` is the context of values that can be either one type or another.  As a data structure it's a type named `\/` with instances a "left" instance named `-\/' and a "right" instance named `\/-'.  For historic reasons exceptional conditions are stored in "left".  In Haskell this type is named `Either`.  Scala's `Either` was almost this but the author was persuaded not to make Scala's `Either` right-biased for `map` and `flatMap`.  Scalaz's `Disjunction` is right-biased.  Given `\/[E,A]` then `map` will transform your value into a `\/[E, B]` while `flatMap` will replace your value with `\/[EE >: E, B]`.

Time for a sidebar.  If we think about `Functor`, `Applicative`, and `Monad` these are termed "Higher-Ordered Types" (HOT).  Recall that a "Higher-Ordered Function" (HOF) is a function that takes other functions as parameters and transforms them.  We can talk about such functions with types.  Thus a `Functor` F's `map` is the HOF that accepts a `A => B` and transforms it into a `F[A] => F[B]` which gets written `map: (A => B) => (F[A] => F[B])`.  The way we talk about HOTs is with a thing called "kinds".  These a bit simpler than types because the only kind to worry about is named `*` and represents where a type is used.  Basic types (Int, String, etc) have kind `*`.  That is to say they don't accept a type to create one but just are types.  Containers like `Option` or `List` have the kind `* -> *`.  They accept a type and create another type much like a simple function might have type `A => B`.  If you want to talk about the kind of a tuple, e.g., Tuple2[A,B], then you would have kind `* -> * -> *` (accept two types and create a third).  Then we get to HOTs like `Functor`.  The kind of these things is `(* -> *) -> *`.  If you've been following along this should make sense.  You take a type-constructor and build a new type.  This is exactly like a HOF accepting a function and building a new function. 

So what does this long-winded discussion have to do with `Disjunction`?  If you look at the kind of `Disjuction` (and Scala, and Haskell's Either) it's `* -> * -> *`.  That doesn't match what `Monad` needs!  The way around this is to "fix" one of the required types.  Scala makes this a little harder than needed by not supplying a convenient syntax.  `Disjuction[E,A]` cannot be a `Monad`.  However `type Disj[A] = Disjunction[E,A]` can be.  The kind of `Disj` is `* -> *` which is exactly what's needed by `Monad`.  This is a technique you'll see over and over in later Wiki pages.

Ok.  You're tired of reading.  I get it.  Here's a curveball.  Scalaz doesn't make use of fixing a type for `Disjunction`.  Scala doesn't require it for everything to hang together.  I did need some place to introduce the concept though and this is the first type that acts like a Monad with kind `* -> * -> *`.

```scala
sealed abstract class \/[+E,+A] {

  def map[B](f: A => B): \/[E,B] =
    ma match {
      case b @ -\/(_) => b
      case \/-(a) => \/-(f(a))

  def ap[EE >: E,B](f: => \/[EE,(A => B)): \/[E,B] =
    f flatMap { g => map(g(_)) }

  def flatMap[EE :> E,B](f: A => \/[EE,B]): \/[EE,B] =
    ma match {
      case b @ -\/(_) => b
      case \/-(a) => f(a)
    }
}

case class -\/[+E](left: E) extends \/[E,Nothing]

case class \/-[+A](right: A) extends \/[Nothing,A]
```