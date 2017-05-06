Welcome to the using-scalaz wiki!

Some notes I've made on using Scalaz.  Look somewhere else for a deeper discussion on the math.  I'm going to assume you are already working with maps and flatMaps.

* [Avoiding the kitchen sink](HowTo-Import)
* [Flip and tap](scalaz.syntax.id)
* [Aggregating Maps](scalaz.syntax.semigroup)
* [Lifting functions](Applicative-For-Fun-and-Profit)
* [All errors vs first error](ValidationNel-vs-Disjunction)
* [Unsucking your Options](MonadTransformers)

There's lots of other goodies in Scalaz.  Hopefully getting your toes wet above will help you when diving in deeper.

These notes grew out of a Slides presentation about using [Using Scalaz at SpotRight](http://slides.com/lannyripple/scalaz-in-spotright#/).

# Somewhere Else

Ok.  I might as well throw my, "What is a monad?", talk here.  Nothing deep since that is much better covered out there on the net.

* [Composition](Composition)
* [Typeclasses](Typeclasses)
* [Monoid](Monoid)
* [Functor](Functor)
* [Applicative](Applicative)
* [Monad](Monad)
  * [Id](Monad-Id)
  * [Option](Monad-Option)
  * [List](Monad-List)
  * [Disjunction](Monad-Disjunction)
  * [Try and Future](Monads-Try-and-Future)
  * [Reader](Monad-Reader)
  * [Writer](Monad-Writer)
  * [State](Monad-State)
* [MonadTransformers](MonadTransformers)

# Other Things

Pointers to things I might want to incorporate once I figure them out myself.

* http://blog.higher-order.com/blog/2015/06/23/a-scala-comonad-tutorial/
* http://www.haskellforall.com/2013/02/you-could-have-invented-comonads.html
* https://www.cl.cam.ac.uk/~dao29/drafts/monad-or-comonad-orchard11-draft.pdf