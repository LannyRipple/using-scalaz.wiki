`Reader` provides the context of calculations that are parameterized on a fixed environment.  Basically this means functions of the form `Env => A` where `Env` is your fixed environment and `A` is some return type.  Everyone has an understanding of basic values in programming.

```scala
// Values
3
"Hello"
Array.empty[Byte]
```

What I found surprising is that functions can be looked at as parametrizable values.  `Reader` allows you to work with such "values" by composing the functions into a single function to which you can provide the environment a single time.

```scala
import scalaz.Reader

case class Config(batchSize: Int)

type RD[A] = Reader[Config,A]

object RD {
  def apply[A](f: Config => A): RD[A] = Reader[Config,A](f)
}

def setBatchSize(conf: Config, size: Int): Config = conf.copy(batchSize = size)
def getBatchSize(conf: Config): Int = conf.batchSize

def scaleBatchSize(scale: Double): RD[Config] =
  for {
    f <- RD((setBatchSize _).curried)
    s <- RD(getBatchSize)
  } yield
    f((scale * s).toInt)

val newConf = scaleBatchSize(2.0).run(Config(3))  // scalaz.Id.Id[Config]

// Recall `type Id[A] = A` so no need to unwrap anything.
newConf.batchSize  // Int = 6
```

It's hard to see the value with examples of this size.  In very large systems that are parameterized on a fixed configuration `Reader` can save having to pass the config around by hand.  There are also monadic functions to modify the configuration temporarily without risking forgetting to unset those modifications for other calls.

A final note about `Reader`, `Writer`, and `State`.  They all end up composing functions.  (`Reader` and `Writer` are just `State` in disguise.)  The real power of these is to build up a library of monadic functions that you can compose together in `flatMap` chains to meet your specific needs.