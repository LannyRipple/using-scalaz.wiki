Lots of things admit Monoid implementations.  One of the neatest of Scalaz tricks is being able to use the fact that if the values of a Map admit a Monoid then the Map itself is a Monoid.  This can be used to tighten up code that would be hard to manage otherwise.

Let us suppose you are presented a text file

```text
Alice,Texas,Houston
Alice,Texas,Austin
Bob,Colorado,Boulder
Bob,Colorado,Denver
Bob,Arkansas,Little Rock
Carol,California,San Jose
Carol,Arkansas,Little Rock
```

and you are asked to turn this into a data structure to answer questions about where people and lived.  I've seen lots of answers involving `Lists` and `groupBy` but to my eye a `Map[String,Map[String,List[String]]]` is also a  solution.  And thanks to Scalaz you can do it as a one-liner.

```scala
import scalaz.std.list._
import scalaz.std.map._
import scalaz.syntax.semigroup._

val input = ???  // Read the text somehow

input.split("\n")
  .map {line =>
    val Array(n,s,c) = line.split(",")
    Map(n -> Map(s -> List(c)))
  }
  .foldLeft(Map.empty[String,Map[String,List[String]]]){_ |+| _}

/*
Map(
  Bob -> Map(
    Arkansas -> List(Little Rock),
    Colorado -> List(Boulder, Denver)
  ), 
  Alice -> Map(
    Texas -> List(Houston, Austin)
  ),
  Carol -> Map(
    Arkansas -> List(Little Rock),
    California -> List(San Jose)
  )
)
*/

```