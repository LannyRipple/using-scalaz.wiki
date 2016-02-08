Scalaz has a couple of helper functions named `|>` and `<|`.  I tend to think of these as "flip" and "kestrel" but most people are probably more familiar with Ruby's "tap" rather than the kestrel combinator.

You can access these just by

```scala
import scalaz.syntax.id._
```

# Flip

Let's say you have some value you've calculated in some way.  As a concrete example the Spark UI _almost_ gets ISO8601 syntax correct and provides dates as `YYYY-MM-DDThh:mm:ss.sssGMT`.  Everything's fine up until that "GMT" hanging off the end (the standard says it should be a "Z").  No problem you think...

```scala
def fixGMT(dateStr: String): String = s"${dateStr.stripSuffix("GMT")}Z"
```

Unless you want to write an implicit wrapper class to add a `.fixGMT` method on Strings you now have to run around using this as

```scala
td(
  if (!lastAttempt.completed) ""
  else
    dtFmt.print(new DateTime(fixGMT(lastAttempt.endTime))
      .withZone(DateTimeZone.UTC) )
)
```

which is ok I guess but when deeply nested in other wrapping calls can be difficult to note that you are doing something special to the String.  Applying `|>` makes this transform stand out a bit more

```scala
import scalaz.syntax.id._

td(
  if (!lastAttempt.completed) ""
  else
    dtFmt.print(new DateTime(lastAttempt.endTime |> fixGMT)
      .withZone(DateTimeZone.UTC) )
)
```

Now I keep calling this operator "flip".  The reason is that we are taking a value `V` and a function `F` which we'd normally call by `F(V)` and we're applying this flip operator to them -- `Tvf == fv`.  This is the T (for "transpose" presumably) combinator in the SKI calculus and the "Thrush" from the book "To Mock a Mockingbird".

# Tap (aka Kestrel)

Importing `syntax.id` also provides you with `<|`.  This is useful to run a side-effect on a value and get the value back.  With fluent interfaces and builders these days there is less need for such a thing but it's nice to have in the toolbox.

Let's look at creating a Solr query.

```scala
val sq = new SolrQuery()
sq.setQuery("content:(hovercraft eels)")
sq.setRows(20)

// use sq
```

with a tap you could write it like this

```scala
import scalaz.syntax.id._

val sq =
  new SolrQuery() <| { s =>
    s.setQuery("...")
    s.setRows(20)
  }
```

although in Scala there's probably even less need for the Kestrel (the K combinator or the "Kestrel" from "Mock a Mockingbird") than normal because you can simply

```scala

val sq = {
  val s = new SolrQuery()
  s.setQuery("...")
  s.setRows(20)
  s
}
```

A form that keeps all the fiddly bits fenced off from the goal of just assigning a value to an identifier.