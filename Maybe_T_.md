## Maybe\<T\> ##

**`SuccincT.Options.Maybe<T>`**

The `Maybe<T>` type is a `struct` version of [`Option<T>`](Option_T_). It is implemented as an almost one-for-one alternative to the latter type for situations where:
1. The developer is more comfortable with the semantics of "maybes" over "options".
2. The use of a `struct` is preferred over the use of a `class` type, eg to avoid problems with `null`.

Like `Option<T>`, `Maybe<T>` provides an optional value of type T. The concept of a *maybe* has its roots in Haskel, but follows the F# convention here by either containing a T value, or [`none`](None) (rather than *Nothing*).

----------
### Construction ###
Instances of `Maybe<T>` cannot be created directly. Instead they can be created via one of two means:
1. Use the two static methods `Maybe<T>.None()` and `Maybe<T>.Some(T value)` to create a `none` or some value, respectively.
2. A value of `T` can be directly used to create a "some value" maybe, eg:
```cs
Maybe<int> o = 1;
```

### Casting between `Option<T>` and `Maybe<T>` ###
Both types implement the implicit cast operator to allow casting between the two, to simplify using `Maybe<T>` with the [`Option<T>` parsers](OptionParsers) and the [`Option<T>` IEnumerable extensions](IEnumerableExtensions). The following code shows some examples of how methods that return an `Option<T>` can be assigned to a `Maybe<T>`:
````csharp
Maybe<int> intValue = "8".TryParseInt();
Maybe<bool> boolValue = "True".TryParseBoolean();
var list = new List<int> {1, 2, 3, 4};
Maybe<int> match = list.TryFirst(item => item == 2);
````
### Equality ###
`Maybe<T>` overrides `Equals` and implements the `==` & `!=` operator pair to provide easy testing of two *maybes* for equality, as demonstrated by the following code:
````csharp
var a = Maybe<int>.Some(1);
var b = Maybe<int>.Some(1);
var c = Maybe<int>.Some(2);
var d = Maybe<int>.None();
var e = Maybe<int>.None();

// The following expressions are all true
a == a
a == b
a != c
d == e
a.Equals(b)
d.Equals(e)
````

Whilst `Maybe<T>` and `Option<T>` can be implicitly cast, I haven't found a way to allow them to be directly tested for equality, without ending up with the compiler complaining that the `.Equals` is ambiguous. This might be solvable (and if you know how I can achieve this, please do let me know!). In the meantime, it's necessary to explicitly cast when doing an equality check with `.Equals` between the two types. The same doesn't apply to `==` though; this works as expected:
```cs
var a = Maybe<string>.Some("1234");
var b = Option<string>.Some("1234");
a.Equals((Maybe<string>)b); // true
a == b;                     // true
````

### Functional Use ###
`Maybe<T>` uses Succinc\<T\>'s pattern matching capabilities to perform an action or generate a result according to its value. Two versions of the match method are directly supported by `Maybe<T>`:

#### Match() ####
`Match()` supports the construction of pattern matches and actions (void methods) to invoke upon match. The pattern must be terminated with `Exec()`.

The format of an option match pattern is as follows:

    option.Match()
          .Some()<optional guard>.Do(value => action on value)
          .None().Do(() => action on no value)
          .Else(option => action on option when no match) | .IgnoreElse()
          .Exec()

`Some()` can take an optional guard of two forms:

    .Some().Of(value1).Or(value2).Or(value3)...Do(value => action on value)
    .Some().Where(value => boolean expression).Do(value => action on value)

Multiple `Some()` expressions may be defined. Each is compared in turn again the value (assume there is one) until a match is found. The action is then invoked and no further matching occurs.

Multiple `None()` expressions can be defined, but - as [`None`](None) has no value, the first will match if the option has no value and so subsequent definitions, and associated actions, will always be ignored.

The `Else` action is used if no match was found. The option itself is passed as a parameter to the associated action. If no action is required when no match occurs, `IgnoreElse` can be used instead.

**If no match is found, and no `Else()` or `IgnoreElse` is defined, a `SuccincT.PatternMatchers.NoMatchException` will be thrown**


#### Match\<TResult\>() ####
`Match<TResult>()` supports the construction of pattern matches and functions returning a `TResult` to invoke upon match. The pattern must be terminated with `Result()`.

The format of an option match pattern is as follows:

    option.Match<T>()
          .Some()<optional guard>.Do(value => func resulting in a T) |
              .Some()<optional guard>.Do(value)
          .None().Do(() => func resulting in a T)
          .Else(option => no match func resulting in a T)
          .Result()

`Some()` can take an optional guard of two forms:

    .Some().Of(value1).Or(value2).Or(value3)...Do(value => func resulting in a T)
    .Some().Where(value => boolean expression).Do(value => func resulting in a T)

Multiple `Some()` expressions may be defined. Each is compared in turn again the value (assume there is one) until a match is found. The function is then invoked and no further matching occurs.

The `Do` part of a `Some` expression takes one of two forms:
````cs
.Do(value => func resulting in a T)
.Do(value)
````
In the first case, a lambda is used. It is passed the value held by the `Option` and returns some `T`.
In the second case, some `T` is just returned.

Multiple `None()` expressions can be defined, but - as [`None`](None) has no value, the first will match if the option has no value and so subsequent definitions, and associated functions, will always be ignored.

The `Else` function is used if no match was found. The option itself is passed as a parameter to the associated function.

**If no match is found, and no `Else()` defined, a `SuccincT.PatternMatchers.NoMatchException` will be thrown**

For further details see the [pattern matching options guide](PatternMatchingMaybes).
### Imperative Use ###
As an alternative to using an option in a functional style, its value can be directly accessed by more traditional, imperative style C# code. Two read-only properties are provided for this purpose:

#### HasValue ####

    public bool HasValue { get; }

True if the option has a value; else false.

#### Value ####

    public T Value { get; }**

If `HasValue` is true, this will return the value held by the option. Otherwise an `InvalidOperationException` will be thrown.

#### ValueOrDefault ####

    public T ValueOrDefault { get; }**

If `HasValue` is true, this will return the value held by the option. Otherwise it will return `default(T)`.

### Deconstruction ###
`Maybe<T>` can be deconstructed to `(bool hasValue, T value)`:
```csharp
var maybe = Maybe<int>.Some(1);
var (hasValue, value) = maybe;
// hasValue == true
// value == 1

var maybeNot = Maybe<int>.None();
var (hasValue, value) = maybeNot;
// hasValue == false
// value == default
```
 
### Extensions ###
As `Option<T>` and `Maybe<T>` can be converted from one to the other, the extension methods provided for, and or using, `Option<T>` can be used with `Maybe<T>` too. [Please see the `Option<T>` page for more details](Option_T_).