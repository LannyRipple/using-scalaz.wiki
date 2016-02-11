So let me say up front if you haven't seen it you should go watch [Erik Bakker's: Options in Futures, how to unsuck them](https://www.youtube.com/watch?v=hGMndafDcc8).  He also has a [github repo](https://github.com/eamelink/flatten) on the same topic.  I'm going to assume you've watched the video and show another monad transformer I recently used.  With two examples you should be able to pick up the idea.

Quick refresher.  The type `GT[F, A]` where `GT` is the monad transformer for monad `G`, `F` is a monad, and `A` is a parameterized type represents values of `F(G(a))` and provides you a `map` that "feels" like it's ignoring the `F`.  It isn't of course but only doing what `map` is supposed to -- namely giving you `f: (A => B) => (GT[F, A] => GT[F, B])`.  (Its `flatMap` is still `A => GT[F, B]` and not quite as easy to work with.)  Thus `OptionT[Future, A]` provides a `map` on values of `Future{ Option(a) }` which acts like it's working on a plain `Option`.  When you are done with your processing on the transformer you can get the transformed value by calling the transformer's `run` method.

To make things simple you'll usually provide a type alias and object for your transformer that helps put values of various shapes into the transformer.  He's a slightly modified example of Erik's `HttpResult`.  It's basically a combination of what he has in the video and in the github repo.

```scala
import scalaz.{EitherT, \/}
import scalaz.std.scalaFuture._
import scalaz.syntax.id._
import scalaz.syntax.std.option._

object AppPredef {

  type HttpResult[A] = EitherT[Future, Result, A]

  object HttpResult {

    def apply[A](v: Future[Result \/ A]): HttpResult[A] = EitherT(v)

    def apply[A](v: Result \/ A): HttpResult[A] = EitherT(Future.successful(v))

    def point[A](v: A): HttpResult[A] = EitherT(Future.successful(\/.right(v)))

    def fromFuture[A](v: Future[A]): HttpResult[A] = EitherT(v.map(\/.right))

    def fail(err: Result): HttpResult[Unit] =
      EitherT(Future.successful(\/.left(err)))

    def require(p: Boolean)(err: => Result): HttpResult[Unit] = if (p) point(()) else fail(err)

    def fromEither[A, B](v: B \/ A)(failure: B => Result): HttpResult[A] =
      EitherT(Future.successful(v leftMap failure))

    def fromEither[A, B](failure: B => Result)(va: B \/ A): HttpResult[A] =
      EitherT(Future.successful(va.leftMap(failure)))

    def fromOption[A](v: Option[A])(failure: => Result): HttpResult[A] =
      EitherT(Future.successful(v \/> failure))

    def fromOption[A](failure: Result)(oa: Option[A]): HttpResult[A] =
      EitherT(Future.successful(oa \/> failure))

    def fromFEither[A, B](failure: B => Result)(fva: Future[B \/ A]): HttpResult[A] =
      EitherT(fva.map {_.leftMap(failure)})

    def fromFOption[A](foa: Future[Option[A]])(failure: => Result): HttpResult[A] =
      EitherT(foa.map {_ \/> failure})

    def fromFOption[A](failure: Result)(foa: Future[Option[A]]): HttpResult[A] =
      EitherT(foa.map {_ \/> failure})
  }
}
```

##Yet Another Monad Transformer

While using the code above in a Play app I came across an endpoint that needed to fetch up to four values from different webservices.  Let's call them wsA, wsB, wsC, wsD. Each webservice provided a, possibly empty, list of records. I needed information from each successive call to determine the correct record to pick out of the next call's records.  Finally if I got partial results, say I found records from wsA and wsB, that was still useful information and I wanted to record at least that much.  (I couldn't continue on since wsC returned no matching records and without wsC I couldn't call into wsD.)

My first approach was to use brute force with HttpRequest.  Something along the lines of

```scala
// Same imports as above

type FL[A] = Future[List[A]]
type FO[A] = Future[Option[A]]

// `mode` is "stage" or "prod"
def wsAs(mode: String): FL[RecA] = ???
def wsBs(mode: String): FL[RecB] = ???
def wsCs(mode: String): FL[RecC] = ???
def wsDs(mode: String): FL[RecD] = ???

def findA(as: FL[RecA]): FO[RecA] = ???
def findB(bs: FL[RecB], ma: Option[RecA]) = ???
def findC(cs: FL[RecC], mb: Option[RecB]) = ???
def findD(ds: FL[RecD], mc: Option[RecC]) = ???

case class ChainResult(ma: Option[RecA], mb: Option[RecB], mc: Option[RecC], md: Option[RecD])

object ChainResult {
  val empty: ChainResult = ChainResult(none[RecA], none[RecB], none[RecC], none[RecD])
}

def endpointStatus(mode: String) = Action.async {
  // start futures so for/yield doesn't serialize them.
  val fxArecs = wsAs(mode)
  val fxBrecs = wsBs(mode)
  val fxCrecs = wsCs(mode)
  val fxDrecs = wsDs(mode)

  val chainResult = for {
    recA <- findA(fxArecs)            |> HttpResult.fromFOption(Ok(ChainResult.empty).toJson))
    recB <- findB(fxBrecs, recA.some) |> HttpResult.fromFOption(Ok(ChainResult.empty.copy(ma = recA.some).toJson))
    recC <- findC(fxCrecs, recB.some) |> HttpResult.fromFOption(Ok(ChainResult.empty.copy(ma = recA.some, mb = recB.some).toJson))
    recD <- findD(fxDrecs, recC.some) |> HttpResult.fromFOption(Ok(ChainResult.empty.copy(ma = recA.some, mb = recB.some, mc = recC.some).toJson))
  } yield
    Ok(ChainResult.empty.copy(recA.some, recB.some, recC.some, recD.some).toJson)
```

I wasn't happy with it at all and why would anyone be?  At each step you are redoing work that got done earlier so you can add just a bit of extra info to it.  I wanted something better.  The `ChainResult` should flow through the transforms and if I can't progress should stop updating.  So that sounds like `State` and Erik showed how to have good success with `Disjunction`.  I finally settled on this bit of loveliness.

```scala
import scalaz.{StateT, \/, -\/, \/-}  // Disjunction, Failure, Success
import scalaz.std.scalaFuture._
import scalaz.syntax.id._

object STFCS {
  type Latch = \/[ChainResult, ChainResult]
  type STFCS[A] = StateT[Future, Latch, A]

  def get: STFCS[Latch] = StateT { s: Latch => Future.successful((s, s)) }

  /**
    * If we get a None update the `Latch` and set it to -\/ so it will ignore further updates.
    * If we get a Some update the `Latch` and carry the computation forward.
    */
  def fromFOption[A](update: ChainResult => ChainResult)(foa: Future[Option[A]]): STFCS[Option[A]] =
    StateT {
      s: Latch =>
        foa.map { oa =>
          if (oa.isEmpty)
            // `oa` will never get exposed because any further updates will be against -\/.
            s.flatMap { rs => -\/(update(rs)) } -> oa
          else
            s.map(update) -> oa
        }
    }
}
```

Sadly `StateT` doesn't provide a `get` that I could figure out how to access but it was easy enough to just copy the definition from `State`.  That leads to this bit of code which does exactly what I was hoping.

```scala
/**
  * Gather data and update the state along the way.  If we can't find some data along the chain
  * (which breaks the chian) the state will get a final update and latch into place.
  *
  * @return
  */
def endpointStatus(mode: String) = Action.async {
  // start futures so for/yield doesn't serialize them.
  val fxArecs = wsAs(mode)
  val fxBrecs = wsBs(mode)
  val fxCrecs = wsCs(mode)
  val fxDrecs = wsDs(mode)

  val stfcs: STFCS[STFCS.Latch] =
    for {
      mrecA <- findA(fxArecs)        |> STFCS.fromFOption(identity)
      mrecB <- findB(fxBrecs, mrecA) |> STFCS.fromFOption {_.copy(ma = mrecA)}
      mrecC <- findC(fxCrecs, mrecB) |> STFCS.fromFOption {_.copy(mb = mrecB)}
      mrecD <- findD(fxDrecs, mrecC) |> STFCS.fromFOption {_.copy(mc = mrecC)}
      state <- STFCS.get
    } yield
      state.map {_.copy(md = mrecD)}

    stfcs.exec(\/-(STFCS.empty)).map { latch =>
      Ok(formatStatus(mode, latch.merge) /*Json*/ )
    }
  }
```