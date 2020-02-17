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
creates `f` as a failure containing the value, `1`.

### Equality ###
`Success<T>` is a struct, which overrides both `Equals` and the `==` & `!=` operator pair to provide value-based equality. In addition, a `Success<T>` can be cast to `bool`, with `success` being `true` and `failure` being `false`. This is demonstrated by the following code:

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
For details on using Succinc\<T\>'s own pattern pattern feature with the `Success<T>` type, see [Pattern matching on `Success<T>`](PatternMatchingSuccess).

As of v8, C# itself has excellent pattern matching support built in to the language. `Success<T>` therefore provides the following deconstruct to allow it's use with position pattern matching:
```cs
public void Deconstruct(out bool isSuccess, out T error);
```
If it holds a `success`, then `isSuccess` will be `true` and `error` will be `default(T)`. Otherwise, `isSuccess` will be `false` and `error` will hold the error value.

This then allows a `Success<T>` to be pattern matched as follows:
```cs
var failure = Success.CreateFailure("error");

var result = failure is (false, var e) ? $"Error has {e}" : "No error";
```

### Imperative Use ###
As an alternative to using a `Success<T>` in a functional style, its value can be directly accessed by more traditional, imperative style C# code. Two read-only properties are provided for this purpose:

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
