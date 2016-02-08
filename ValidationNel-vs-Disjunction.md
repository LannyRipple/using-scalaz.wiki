So I said I wasn't going to get into the math of all this and I'm not really but there is an interesting distinction between Applicative and Monad.  That distinction is that Applicative can't make choices.  If we look at something like `Apply[AA].apply7` the application will "open" all the `AA` values even if the eventual result might be `AA` unit.  You can use this to your advantage with something named `ValidationNel`.

On the other side of the fence there is the Monad.  It can make choices.  Embedded in the `flatMap: A => M[B]` is no restriction on which `M[B]` is returned.  (The Applicative can return any "final" result but it can't help but evaluate all its inputs and deal with their effects.)  The long and short of this is when dealing with error handling with an Applicative you can gather up all errors and with a Monad you only get to deal with the first.

We'll look at the Monad side first.  Sometimes first-error is all you desire.  Let's set up the situation.  You are collecting data from external sources.  Maybe that data isn't available for some reason.  That sounds like `Option`s but it could also be Scalaz's `Disjuction` which is pretty much Scala's `Either` but right-biased for `map` and `flatMap`.  So

```scala
import scalaz.\/  // Aka, Disjunction

type ErrorMsg = String

case class Person(id: Int, name: String, roles: List[String])

def buildPerson(id: Int): \/[Error, Person] =
  for {
    name <- fetchName(id)  // Int => \/[ErrorMsg, String]
    roles <- fetchRoles(id)  // Int => \/[ErrorMsg, List[String]]
  } yield Person(id, name, roles)
```

We'll get one of three results with this code.  We'll get a `\/-[Person]' or we'll get `-\/[ErrorMsg]' containing either the error message that the name could not be fetched or that the roles could not be fetched.  Note that even though fetching the `roles` doesn't depend on the `name` the first error stops processing.  If you think about it this makes sense.  As soon as the value of the `Disjunction` goes to `-\/' (aka, Failure) then `flatMap` stops doing anything with it and passes it down the chain.

Now let's turn our attention to Scalaz's `Validation`.  It's a lot like `Disjunction` but only has an `Applicative` instance and not a `Monad`.  Because it's `Applicative` we can "run" all the effects and collect them up as we go.

