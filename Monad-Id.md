`Id` is the simplest `Monad`.

```scala
case class Id[+A](run: A) {
  def map(f: A => B): Id[B] = Id.map(this)(f)
  def ap(f: Id[A => B]): Id[B] = Id.ap(this)
}

object Id extends Monad[Id] {
  def apply[A](a: A): Id[A] = point(a)

  // From Functor
  def map[A](ma: Id[A])(f: A => B): Id[B] =
    f(ma.run)

  // From Applicative
  def point[A](a: A): Id[A] = Id(a)

  def ap[A,B](ma: Id[A])(f: Id[A => B]): Id[B] =
    f.run(ma.run)

  // From Monad
  def flatMap[A](ma: Id[A])(f: A => M[B]): M[B] =
    f(ma.run)
}