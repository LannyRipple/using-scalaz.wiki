`Applicative` is where things start to get beyond things that might seem obvious in a lot of programming languages.  Let's ease into it.

Suppose I have a function.  We'll do something different then `addem`.

```scala
def padem(text: String, extra: Int): Int =
  text.length + extra
```

Not rocket science.  Now suppose that my `text` came in from some external, possibly unreliable, source.

```scala
def getText(uri: URI): Option[String] = ???
```

If we want to use `padem` with this bit of text we can't just pass it in.

```scala
val mtext = getText(someURI)
val extra = 3

val mpad =
  mtext.map{ text => padem(text, extra)
```

That's great for a single `Functor` value but what if we have something like.

```scala
// Bear with me.  I know we could call padem twice and add.
def doublePad(text1: String, extra1: Int, text2: String, extra2: Int): Int = ???

val mtext1 = getText(someURI1)
val mtext2 = getText(someURI2)

val mpad =
  for {
    text1 <- mtext1
    text2 <- mtext2
  } yield
    doublePad(text1, 2, text2, 3)
```

Ok.  That works.  If we just had a single place in the code this happened that wouldn't be troublesome.  But if we were working with a bunch of `Functor`s (and for for/yield you actually need `Monad`s) it would all get rather boiler-plate-y (new word!).

An ideal solution might be if we could lift `doublePad` to work on `Option` values.  And that's exactly what `Applicative` does.  Recall back to `Functor`.  At this point we know how to change the type of a collection's values but we haven't seen a generic way to create a collection.  `Applicative` introduces a method named `point` which can move a value into the `Applicative`.  That's a fancy way of saying it's a constructor.

```scala
trait Applicative[F[_]] extends Functor[A] {
  def point(a: A): F[A]

  def ap(fa: F[A])(f: F[A => B]): F[B]

  // Being Applicative we can deal for Functor
  override def map(fa: F[A])(f: A => B): F[B] =
    ap(fa)(point(f)) 
}
```

It also introduces `ap` which can apply a function in a collection to values in the collection.  Note that like `map` Scala makes it harder to see what's going on

```scala
ap: F[A => B] => (F[A] => F[B])
```

Ok.  A little sidebar.  In Haskell, where this pattern was discovered, you apply functions to values in lambda order.  Thus

```haskell
padem s e = (length s) + e

-- normal application
pad = padem text extra

-- applicative application
mpad = padem <$> mtext <*> mextra
```

In Haskell other than the extra operators `<$>` and `<*>` which are needed to make `Applicative` work, the function call order looks almost exactly like normal function application.  Things aren't as nice in Scala but Scalaz's [use of `Apply`](Applicative For Fun and Profit) helps a lot and allows for the amazingly useful [ValidationNel](Validation vs Disjunction).

