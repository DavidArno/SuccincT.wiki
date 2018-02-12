## Success\<T\> ##

**SuccincT.Options.Option&lt;T&gt;**

Provides a `success` (effectively, `true`) or a `failure` value of type `T`. This can be thought of as the semantic opposite of an option/maybe type.

----------

### Construction ###
Instances of `Success<T>` can be created via one of the following means:
1. `new Success<T>()` will create a `success`,
2. Use the two static method `Success.CreateFailure()` to create a `failure`,
3. A value of `T` can be directly used to create a `failure`, eg:
```cs
Failure<int> f = 1;
```
creates `o` as an option containing the value, `1`.

### Equality ###
`Success<T>` is a struct, which overrides both `Equals` and the `==` & `!=` operator pair to provide value-based equality. In addition, a `Success<T>` can be cast to `bool`, with `success` being `true` and `failure` being `false. This is demonstrated by the following code:

````csharp
var a = Success<int>();
var b = Success<int>();
var c = Success.CreateFailure(1);
var d = Success.CreateFailure(1);

// The following expressions are all true
a == a
a == b
a == true
a != c
c == d
c == false
a.Equals(b)
c.Equals(d)
````


### Functional Use ###
`Success<T>` uses Succinc\<T\>'s pattern matching capabilities to perform an action or generate a result according to its value. Two versions of the match method are directly supported by `Success<T>`:

#### Match() ####
`Match()` supports the construction of pattern matches and actions (void methods) to invoke upon match. The pattern must be terminated with `Exec()`.

The format of an option match pattern is as follows:

    Success.Match()
           .Error()<optional guard>.Do(value => action on value)
           .Success().Do(() => action on no value)
           .Else(Success => action on success when no match) | .IgnoreElse()
           .Exec()

`Error()` can take an optional guard of two forms:

    .Error().Of(value1).Or(value2).Or(value3)...Do(value => action on value)
    .Error().Where(value => boolean expression).Do(value => action on value)

Multiple `Error()` expressions may be defined. Each is compared in turn again the value (assume there is one) until a match is found. The action is then invoked and no further matching occurs.

Multiple `Success()` expressions can be defined, but - as the first will match if the value under test is `success` and so subsequent definitions, and associated actions, will always be ignored.

The `Else` action is used if no match was found. The success value itself is passed as a parameter to the associated action. If no action is required when no match occurs, `IgnoreElse` can be used instead.

**If no match is found, and no `Else()` or `IgnoreElse` is defined, a `SuccincT.PatternMatchers.NoMatchException` will be thrown**


#### Match\<TResult\>() ####
`Match<TResult>()` supports the construction of pattern matches and functions returning a `TResult` to invoke upon match. The pattern must be terminated with `Result()`.

The format of an option match pattern is as follows:

    success.Match<T>()
           .Error()<optional guard>.Do(value => func resulting in a T) |
               .Error()<optional guard>.Do(value)
           .Success().Do(() => func resulting in a T)
           .Else(success => no match func resulting in a T)
           .Result()

`Error()` can take an optional guard of two forms:

    .Error().Of(value1).Or(value2).Or(value3)...Do(value => func resulting in a T)
    .Error().Where(value => boolean expression).Do(value => func resulting in a T)

Multiple `Error()` expressions may be defined. Each is compared in turn again the value (assume there is one) until a match is found. The function is then invoked and no further matching occurs.

The `Do` part of a `Error` expression takes one of two forms:
````cs
.Do(value => func resulting in a T)
.Do(value)
````
In the first case, a lambda is used. It is passed the value held by the `Success` and returns some `T`.
In the second case, some `T` is just returned.

Multiple `Success()` expressions can be defined, but the first will match if the success has no error value and so subsequent definitions, and associated functions, will always be ignored.

The `Else` function is used if no match was found. The option itself is passed as a parameter to the associated function.

**If no match is found, and no `Else()` defined, a `SuccincT.PatternMatchers.NoMatchException` will be thrown**

For further details see the [pattern matching success\<T\> guide](PatternMatchingSuccess).

### Imperative Use ###
As an alternative to using an option in a functional style, its value can be directly accessed by more traditional, imperative style C# code. Two read-only properties are provided for this purpose:

#### IsFailure ####
```cs
public bool IsFailure { get; }
```
True if the `Success<T>` has a failure value; else false.

#### Failure ####
```cs
public T Value { get; }
```
If `IsFailure` is true, this will return the failure value. Otherwise an `InvalidOperationException` will be thrown.


### Deconstruction ###
`Success<T>` can be deconstructed to `(bool isSuccess, T failure)`:
```csharp
var failure = Success.CreateFailure(1);
var (isSuccess, error) = failure;
// isSuccess == false
// error == 1

var success = new Success<int>();
var (isSuccess, error) = success;
// isSuccess == true
// error == default
```
