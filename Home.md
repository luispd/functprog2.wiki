Functional languages use a different paradigm than imperative and object oriented languages. They use side effect free functions as a basic building block in the language. This enables lots of things and makes a lot of things more difficult (or in most cases different from what people are used to)

One of the biggest advantages with functional programming is that the order of execution of side effect free functions is not important. For example in erlang this is used to enable concurrency in a very transparent way. And because functions in functional languages behave very similar to mathematical functions it's easy to translate those into functional languages. In some cases this can make code more readable.

Traditionally one of the big disadvantages of functional programming was also the lack of side effects. It's very difficult to write useful software without IO, but IO is hard to implement without side-effects in functions.

# - side efects
Side-effects (specifically not having referential transparency) make the result of your code depend on the order of execution of the statements. Thus a change to the order of invoking some pair of function calls, could possibly alter behavior in a disconnected area of your program. This is because they weren't really disconnected, due to the mutual sharing of side-effects.

# - val vs. def vs. lazy val

 168
down vote
accepted
	

Method def even evaluates on call and creates new function every time (new instance of Function1).

`def even: Int => Boolean = _ % 2 == 0`
`even eq even`
`//Boolean = false`

`val even: Int => Boolean = _ % 2 == 0`
`even eq even`
`//Boolean = true`

With def you can get new function on every call:

`val test: () => Int = {`
  `val r = util.Random.nextInt`
  `() => r`
`}`

`test()`
`// Int = -1049057402`
`test()`
`// Int = -1049057402 - same result`

`def test: () => Int = {`
  `val r = util.Random.nextInt`
  `() => r`
`}`

`test()`
`// Int = -240885810`
`test()`
`// Int = -1002157461 - new result`

val evaluates when defined, def - when called:

`scala> val even: Int => Boolean = ???`
`scala.NotImplementedError: an implementation is missing`

`scala> def even: Int => Boolean = ???`
`even: Int => Boolean`

`scala> even`
`scala.NotImplementedError: an implementation is missing`

Note that there is a third option: lazy val.

It evaluates when called the first time:

`scala> lazy val even: Int => Boolean = ???`
`even: Int => Boolean = <lazy>`

`scala> even`
`scala.NotImplementedError: an implementation is missing`

But returns the same result (in this case same instance of FunctionN) every time:

`lazy val even: Int => Boolean = _ % 2 == 0`
`even eq even`
`//Boolean = true`

`lazy val test: () => Int = {`
  `val r = util.Random.nextInt`
  `() => r`
`}`

`test()`
`// Int = -1068569869`
`test()`
`// Int = -1068569869 - same result`

Performance

val evaluates when defined.

def evaluates on every call, so performance could be worse then with val for multiple calls. You'll get the same performance with a single call. And with no calls you'll get no overhead from def, so you can define it even if you will not use it in some branches.

With a lazy val you'll get a lazy evaluation: you can define it even if you will not use it in some branches, and it evaluates once or never, but you'll get a little overhead from double check locking on every access to your lazy val.

As @SargeBorsch noted you could define method, and this is the fastest option:

def even(i: Int): Boolean = i % 2 == 0

But if you need a function (not method) for function composition or for higher order functions (like filter(even)) compiler will generate a function from your method every time you are using it as function, so performance could be slightly worse than with val.
