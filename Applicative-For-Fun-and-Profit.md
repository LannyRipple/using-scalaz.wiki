Lifting functions is a simple concept.  Suppose you have `def addem(a: Int, b: Int): Int = a + b`.  What do you do if you've got `Option[Int]`s to work with?  There's the do-it-yourself method

```scala
def addemOpts(ma: Option[Int], mb: Option[Int]): Option[Int] =
  for {
    a <- ma
    b <- mb
  } yield f(a,b)
```

But that's a bit of a pain to do every time.  That's where Scalaz's `Apply` is your friend.  Got some `Option[Int]`s (or any Applicative.  All Monads are Applicative so the usual suspects will work.) and want to `addem`?  All you need is

```scala
import scalaz.Apply
import scalaz.std.option._

Apply[Option].apply2(3.some, 4.some){_ + _}  // Option[Int] = Some(7)
Apply[Option].apply2(3.some, 4.some)(addem)  // Option[Int] = Some(7)

import scalaz.syntax.std.option._

Apply[Option].apply2(none[Int], 4.some)(addem)  // Option[Int] = None
```

Scalaz has an Applicative builder syntax but once you know about `apply2`, ..., `apply12` there really isn't much need for it.