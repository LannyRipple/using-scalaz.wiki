`Option` provides the context of a calculation that might fail.

```scala
def bind[A,B](ma: Option[A])(f: A => Option[B]): Option[B] =
  ma match {
    case Some(a) => f(a)
    case None => None
  }
```

As soon as you hit `None` any future `flatMap` calls will just keep giving you `None`.

```scala
type Thing = ???

def reallyExpensiveCalcuation[A,B](p1: A, p2: B): Thing = ???

val mThing =
  for {
    p1 <- mp1
    p2 <- mp2
  } yield
    reallyExpensiveCalcuation(p1, p2)
```

Above if either `mp1` or `mp2` are `None` then `reallyExpensiveCalculation` will never get called.

In Haskell this type is named `Maybe` which is why you'll see me prefixing identifiers with an "m".