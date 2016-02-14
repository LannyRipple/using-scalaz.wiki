`Try` provides the context of calculations that capture exceptions.  `Future` provides the context of calculations that work in parallel and will eventually provide a value.  They are lumped together because `Future` encapsulates `Try` but adds parallelism.

`Try` is a lot like a customized `Disjunction`.  Its `Failure` instance is what you get if your calculation threw an exception.  `Success` is what you get for running code and provides `map` and `flatMap`.

`Future` feels a bit like `Try` in that if your calculations throw exceptions you get back a `Failure` value.  On the `Success` side you get a placeholder such that when your value is eventually available you can transform it (via `map`) or start a new `Future` based on the current's contents (via `flatMap`).

I've lumped these together for another reason.  They can't be `Monad`s.  There is an algebra that `Monad`s have to follow and these two violate one of the rules.  That said the violation is (usually) a corner-case and you can treat them enough like a `Monad` that you can get a lot of good work out of them.

One thing I'll mention here is that `Future` has a gotcha.  If you have computations that depend on each other then a standard `flatMap` chain is what you should reach for.  Suppose we had a site that the user could select from actions to perform.  One of them is to "Get the weather".  When requested we'd open a dialog to get the city of interest and then fetch the weather for that city.  Each step depends on information from the previous step.

```scala
def getWeather(): Future[WeatherReport] =
  for {
    city <- getCityFromUser()
    weather <- getWeather(city)
  } yield
    weather
```

Notable here is that the `Future` started with `getWeather()` cannot even begin until we know what city to check on.

Now consider a slightly different use case.  We have stored many weather URLs in some external database with the idea that they occasionally change and that we want a local weather URL for any particular city.  We'll want to retrieve the right URL based on the city but we don't have to know the city in advance to fetch what will eventually be a `City => URL`.  (Perhaps embodied in a `Map` or as a `Function1`.)  If we start the URL fetch after we grab the city we won't actually be running the computations in parallel.  When calculations don't depend on each other start them outside of a `for/yield` or `flatMap` chain.

```scala
def getWeather(): Future[WeatherReport] = {
  val fxCityUrls = fetchUrls()

  for {
    city <- getCityFromUser()
    url <- fxCityUrls(city)
    weather <- getWeather(url)
  } yield
    weather
}
```