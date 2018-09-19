`State` provide the context of calculations with mutable state.  And yeah, Scala has that everywhere already.  What `State` brings to the table is manipulation of mutable state that doesn't allow action-at-a-distance bugs into your code when you accidentally update your mutable state somewhere far away from where the bug presents.

Rather than duplicate the example I'll just point you at [the second MonadTransformer example](MonadTransformers#yet-another-monad-transformer).  It's using StateT instead of State but since the point of a `MonadTransformer` is to bypass the outer shell (in this case `Future`) this is still an excellent example.

Another system to which I was able to use `State` to good advantage was to normalize URLs.  Things like lower-casing or URL rewrites would be easy enough to do over a custom class holding the URL parts but but using `State` I was able to be very explicit about the transformations and at the same time know that updates wouldn't occur out of order or in a way ("I'll just update this part here.  It shouldn't cause problems elsewhere") which ended up causing problems.

## Now With Examples

Suppose we want to build a little calculator.  It will add numbers but also be able to maintain a stack similar to an RPN calculator.  Thus `2 + 3 + 4` can be "programmed" as `push(2)`, `push(3)`, `add()`, `push(4)`, `add()`.  We'll throw in a `pop()` and `peek()` as helper functions.  And... we want to do all this without using mutable variables.

```scala
type Stack = List[Int]
final val emptyStack = List.empty[Int]
final val noAnswer = Option.empty[Int]

def push(stack: Stack, in: Int): (Stack, Int) = (in :: stack) -> in

def pop(stack: Stack): (Stack, Option[Int]) = {
  if (stack.isEmpty)
    stack -> noAnswer
  else {
    val h :: ts = stack
    ts -> Option(h)
  }
}

def add(stack: Stack): (Stack, Option[Int]) = {
  val (stack1, mx) = pop(stack)
  val (stack2, my) = pop(stack1)
  val mv = for {
    x <- mx
    y <- my
  } yield x + y
  mv.fold(stack -> noAnswer){v => (v :: stack2) -> mv}
}
    
def peek(stack: Stack): (Stack, Option[Int]) = stack -> stack.headOption

def program(x: Int, y: Int, z: Int): Int = {
  val stack = emptyStack
  val (stack1, _) = push(stack, x)
  val (stack2, _) = push(stack1, y)
  val (stack3, _) = add(stack2)
  val (stack4, _) = push(stack3, z)
  val (stack5, answer) = add(stack4)

  answer.get
}

> program(2, 3, 4)
res0: Int = 9
```

So now we an write "programs" with our language.  Bit of a pain though (and you should have seen the REPL debugging).  Over and over we keep seeing a function taking a stack and returning a stack and an answer.  Let's clean that up.

```scala
case class Calc[+A](run: Stack => (Stack, A))
```

This will let us write things like `push` as

```scala
def push(in: Int): Calc[Int] = Calc { stack =>
  (in :: stack) -> in
}
```

We can also throw in a `map` in case we want to change the answer without grabbing the stack.

```scala
// inside case class Calc[+A]
  def map[B](f: A => B): Calc[B] = Calc { stack: Stack =>
    val (stack1, a) = run(stack)
    stack1 -> f(a)
  }
```

You see this pattern a lot where you know someone will eventually give you a Stack to work with so you can make a function to deal with it when it arrives.  At this point we haven't really cleaned anything up.  What we need is some way to take two Calcs and bind them together in a way that the transformed Stack from running the first Calc is handed to the second.  Let's write exactly what I just said.

```scala
// inside case class Calc[+A]
  def andThen[B](cb: Calc[B]): Calc[B] = Calc { stack: Stack =>
    val (stack1, _) = run(stack)  // we can ignore the answer
    cb.run(stack1)
  }
```

This is closer.  We could now write our program like so

```scala
def program(x: Int, y: Int, z: Int): Int = {
  val init = Calc[Stack] { stack => (stack, stack) }
  val work =
    init
      .andThen(push(x))
      .andThen(push(y))
      .andThen(add)
      .andThen(push(z))
      .andThen(add)

  work.run(emptyStack)._2.get
}
```

What we're really after though is a Monad.  So thinking about this for a Monad we need a Functor (something you can map over.  Done.); we need pure/point which given an `A` creates `Monad[A]`; and we need bind/flatMap which given a `Monad[A]` and an `A => Monad[B]` will give use a `Monad[B]`.

```scala
case class Calc[+A](run: Stack => (Stack, A)) {
  // Helpers
  def exec(stack: Stack): Stack = run(stack)._1
  def eval(stack: Stack): A = run(stack)._2

  // Functor
  def map[B](f: A => B): Calc[B] = Calc { stack: Stack =>
    val (stack1, a) = run(stack)
    stack1 -> f(b)
  }

  // Monad
  def flatMap[B](f: A => Calc[B]): Calc[B] { stack: Stack =>
    val (stack1, a) = run(stack)  // run ourselves to get an A
    val cb = f(a)                 // get a Calc[B]
    cb.run(stack1)                // return a (Stack, B) based on our stack (stack1) result
  }
}

object Calc {
  // Monad point
  def point[A](in: A): Calc[A] = Calc { stack => (stack, in) }

  // Helpers
  def init: Calc[Stack] = Calc { stack => (stack, stack) }
  def get: Calc[Stack] = init
  def put(in: Stack): Calc[Stack] = Calc { _ => (in, in) }
}
```

Now we can write a program as clean as Scala's for-syntax allows

```scala
def program(x: Int, y: Int, z: Int): Int = {
  val work = for {
    _ <- init
    _ <- push(x)
    _ <- push(y)
    _ <- add
    _ <- push(z)
    answer <- add
  } yield answer

  work(emptyStack).eval
}
```

In other documentation I've spoken of the container/context duality of Monads.  Here you can see that while we are working with a container (of a function) we get a lot more utility by thinking of Calc as a context that threads state through a computation changing it as it goes.

From here it's an easy step to parameterize the type of state and end up with the State monad

```scala
trait State[S,+A] extends Monad[A] {
  def run: S => (S,A)
}
```

## REPL Ready Code

```scala
object StatelikeExample {

    type Stack = List[Int]
    final val emptyStack = List.empty[Int]
    final val noAnswer = Option.empty[Int]

    case class Calc[+A](run: Stack => (Stack, A)) {
      def exec(in: Stack): Stack = run(in)._1
      def eval(in: Stack): A = run(in)._2

      def map[B](f: A => B): Calc[B] = Calc { stack: Stack =>
        val (stack1, a) = run(stack)
        stack1 -> f(a)
      }

      def flatMap[B](f: A => Calc[B]): Calc[B] = Calc { stack: Stack =>
        val (stack1, a) = run(stack)
        val cb = f(a)
        cb.run(stack1)
      }
    }

    object Calc {

      object Ops {
        def init: Calc[Stack] = Calc { stack => (stack, stack) }
        def get: Calc[Stack] = init
        def put(in: Stack): Calc[Stack] = Calc { _ => (in, in) }
      }
    }

    import Calc.Ops._

    def push(in: Int): Calc[Int] = Calc { stack => (in :: stack) -> in }

    def pop: Calc[Option[Int]] = Calc { stack =>
      if (stack.isEmpty)
        stack -> noAnswer
      else {
        val h :: ts = stack
        ts -> Option(h)
      }
    }

    def add: Calc[Option[Int]] = Calc { stack =>
      val pop2 = for {
        _ <- init
        mx <- pop
        my <- pop
      } yield (mx -> my)

      val (poppedStack, (mx, my)) = pop2.run(stack)

      val mv = for {
        x <- mx
        y <- my
      } yield x + y

      mv.fold(stack -> noAnswer){v => (v :: poppedStack) -> mv}
    }
        
    def peek: Calc[Option[Int]] = Calc { stack => stack -> stack.headOption }

    def program(x: Int, y: Int, z: Int): Int = {
      val work = for {
        _ <- init
        _ <- push(x)
        _ <- push(y)
        _ <- add
        _ <- push(z)
        answer <- add
      } yield answer

      work.eval(emptyStack).get
    }
}

import StatelikeExample._

program(2,3,4)
```