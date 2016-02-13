And finally we are here.  `Monad`.  I'm very much reminded of a quote [attributed to John Von Neumann](https://en.wikiquote.org/wiki/John_von_Neumann).  When told that a researcher didn't understand something he replied

> Young man, in mathematics you don't understand things. You just get used to them.

And so it goes with `Monad`.

```scala
trait Monad[M[_]] extends Applicative[M] {
  def bind[A,B](ma: M[A])(f: (A => M[B])): M[B]  // aka Scala's flatMap

  // Being Monad we can deal for Functor
  override def map[A,B](ma: M[A])(f: A => B): M[B] =
    bind(ma){a => point(f(a)}

  // Being Monad we can deal for Applicative
  // Use by-name to avoid calculation where possible
  override def ap[A,B](ma: => M[A])(f: => M[A => B]): M[B] = {
    lazy val ma0 = ma
    bind(f)(map(ma0))
  }

  /*
     Here's what's going on with `ap`

     ap(ma)(f)
     bind(f)(map(ma))
     let h = map(ma)
         h = {(g: A => B) => bind(ma){a => point(g(a))}}
     bind(f)(h)
     // Unpack f and apply h.
     // Let `run` be however you unpack the Monad
     // This overlooks effects but simplifies for demonstration
     h(f.run: A => B)
     bind(ma){a => point(f.run(a))
     let e = {(a: A) => point(f.run(a)}
     bind(ma)(e)
     // Unpack ma and apply e
     e(ma.run: A)
     point(f.run(ma.run)): M[B]
  */
}
```

And again with how Scala hides what's going on.

```
bind: (A => M[B]) => (M[A] => M[B])
```

In an effort to help you, "get used to monads", I'm just going to tell you what they do and a few other aspects about them.  First, you should know that an alternate construction for `Monad` involves this function

```scala
def join(mma: M[M[A]]): M[A]
```

This looks a bit odd but suppose we had a function that takes a `userid` and returns a `username` if one exists in the authentication data store you are using.  And earlier you had done some processing which gave you a `userid` but again the calculations could fail or not be able to calculate the needed userid(s).

```scala
def id2name(id: Int): Option[String] = ???

val mid = Option(42)

// At this point we only know about Functors and Applicatives
val mmname = mid.map(id2name)  // Option[Option[String]]
```

and that's where using `Option` as a `Monad` would be helpful.

```scala
// Scalaz uses `bind` but just using Scala's `flatMap`
val mname = mid.flatMap(id2name)  // Option[String]
```

The second thing about "getting used" to `Monad` is to just think of `flatMap` as replacing the `M[A]` you are working on with a new `M[B]`.  Each `Monad` has a different implementation (which is why they don't compose and you need to use [MonadTransformers](MonadTransformers) for such things.) and you can get bogged down thinking about how they all work under the covers.  Just remember the usecase that you have a `Monadic` value and you want to calculate a new one to use based on the contents of the current one.

A little sidebar about that last thought.  With `Applicative` you can apply a function in a monadic context but you can't branch your logic.  All the `Applicative` values get unpacked and the values fed to the lifted function being called.  With `Monad` though you can make decisions in your logic which means you won't necessarily have to evaluate all the monadic values.  Each has it's place at different times.  A nice rule of thumb is that if you can make your processing work with `Applicative` do that because all `Monad`s are `Applicative` but not vice versa.

```scala
import scalaz.Apply
import scalaz.std.option._
import scalaz.syntax.std.option._
import scalaz.syntax.id._

def addFour(a: Int, b: Int, c: Int, d: Int): Int = ???

Apply[Option].apply4(1.some, 2.some, 3.some, 4.some)(addFour)
// Option[Int] = Option[10]

def AddFourM(ma: Option[Int], mb: Option[Int], mc: Option[Int], md: Option[Int]): Option[Int] = {

  def hateTwos(ma: Option[Int]): Option[Int] =
    ma.flatMap{a => if (a == 2) None else a.some}

  for {
    a <- ma |> hateTwos
    b <- mb |> hateTwos
    c <- mc |> hateTwos
    d <- md |> hateTwos
  } yield
    addFour(a, b, c, d)
}

// In the call below 3.some and 4.some will never be evaluated.
monAddFour(1.some, 2.some, 3.some, 4.some)  // Option[Int] = None
```

As you can see using `Apply` you can only apply the lifted function.  With `Monad` you can make decisions about your values while unpacking them.

A final work about thinking about `Monad` is to consider them both as data structures and as "values in a context".  Some `Monad`s don't really do data structure-y things.  What does taking a value out of a `Future` really mean?

See the [Home](Home) page for a long list of Monads to talk about contexts and implementation.