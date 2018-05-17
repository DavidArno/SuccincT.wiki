## Union\<T1, T2, T3, T4\> ##

**SuccincT.Unions.Union\<T1, T2, T3, T4>**

Provides a union of types `T1`, `T2`, `T3` and `T4`. Modelled on F# discriminated unions. Contains one of a `T1` value, `T2` value, `T3` value, or a `T4` value exclusively.

----------

### Construction ###
Instances of `Union<T1, T2, T3, T4>` are either created via the overloaded constructor or via a [union creator](UnionCreators). Because unions can be directly created, `T1`, `T2`, `T3` and `T4` must be of sufficiently different types for the compiler to be able to choose the correct constructor.

#### Creation via constructors ####
````csharp
    public Union(T1 value)
````
````csharp
    public Union(T2 value)
````
````csharp
    public Union(T3 value)
````
````csharp
    public Union(T4 value)
````

Using constructors,union instances are created just like any other class:
````csharp
enum Colors { Red, Green, Blue };
var v1 = new Union<int, string, double, Colors>(1);
var v2 = new Union<int, string, double, Colors>("2");
var v3 = new Union<int, string, double, Colors>(1.0);
var v4 = new Union<int, string, double, Colors>(Colors.Blue);
````

#### Creation via union creators ####
````csharp
public static UnionCreator<T1, T2, T3, T4> Creator()
````
Creates an instance of a union creator, which can be used thus:
````csharp
enum Colors { Red, Green, Blue };
var creator = Union<int, string, double, Colors>.Creator();
var v1 = creator.Create(1);
var v2 = creator.Create("2");
var v3 = creator.Create(3.0);
var v4 = creator.Create(Colors.Blue);
````
### Equality ###
Whilst `Union<T1, T2, T3, T4>` is a class, not a struct, it overrides both `Equals` and the `==` & `!=` operator pair to provide value-based equality, as demonstrated by the following code:

````csharp
enum Colors { Red, Green, Blue };
var creator = Union<int, string, double, Colors>.Creator();
var a = creator.Create(1);
var b = creator.Create(1);
var c = creator.Create(2);
var d = creator.Create("1");
var e = creator.Create("1");
var f = creator.Create(1.0);
var g = creator.Create(Colors.Red);

// The following expressions are all true
a == a
a == b
a != c
b != d
d == e
a.Equals(b)
d.Equals(e)
f != a   // int and double are different types, so the values aren't compared.
g != a
````

### Functional Use ###
`Union<T1, T2, T3, T4>` uses Succinc\<T\>'s pattern matching capabilities to perform an action or generate a result according to its value. Two versions of the match method are directly supported by `Union<T1, T2, T3, T4>`:

#### Match() ####
````csharp
    public OptionMatcher<T1, T2, T3, 4> Match()
````
`Match()` supports the construction of patterns resulting in actions (void methods) to invoke upon a sucessful match. The pattern definition must be terminated with `Exec()`.

The format of an option match pattern is as follows:

    option.Match()
          .Case1()|CaseOf<T1>()<optional guard>.Do(value => action on value)
          .Case2()|CaseOf<T2>()<optional guard>.Do(value => action on value)
          .Case3()|CaseOf<T3>()<optional guard>.Do(value => action on value)
          .Case4()|CaseOf<T4>()<optional guard>.Do(value => action on value)
          [.Else(union => action on no match) |
           .IgnoreElse()]
          .Exec();

`Case1()`, `Case2()`, `Case3()` and `Case4()` can take an optional guard of two forms:

    .CaseN().Of(value1).Or(value2).Or(value3)...Do(value => action on value)
    .CaseN().Where(value => boolean expression).Do(value => action on value)

`CaseOf<type>()` can likewise take those optional guards:

    .CaseOf<type>().Of(value1).Or(value2).Or(value3)...Do(value => action on value)
    .CaseOf<type>().Where(value => boolean expression).Do(value => action on value)

Multiple `Case1()`, `Case2()`, `Case3()`, `Case4()` and `CaseOf<type>()` expressions may be defined. Each is compared in turn against that type's value (assuming there is one) until a match is found. The action is then invoked and no further matching occurs.

The `Else` action is used if no match was found. The union itself is passed as a parameter to the associated action. If no action is required when no match occurs, `IgnoreElse` can be used instead.

**If no match is found, and no `Else()` or `IgnoreElse` is defined, a `SuccincT.PatternMatchers.NoMatchException` will be thrown**

**If `CaseOf<type>` is used, with `type` being different to both `T1` and `T2`, a `SuccincT.PatternMatchers.InvalidCaseOfTypeException` will be thrown** 

#### Match\<TResult\>() ####
````csharp
    public OptionMatcher<T1, T2, T3, T4, TResult> Match<T>()
````
`Match<T>()` supports the construction of patterns resulting in functions returning a `TResult` to invoke upon match. The pattern must be terminated with `Result()`.

The format of an option match pattern is as follows:

    option.Match<T>()
          .Case1()|CaseOf<T1>()<optional guard>.Do(value => func resulting in a T)
          .Case2()|CaseOf<T2>()<optional guard>.Do(value => func resulting in a T)
          .Case3()|CaseOf<T3>()<optional guard>.Do(value => func resulting in a T)
          .Case4()|CaseOf<T4>()<optional guard>.Do(value => func resulting in a T)
          .Else(union => no match func resulting in a T)
          .Result()

`Case1()`, `Case2()`, `Case3()` and `Case4()` can take an optional guard of two forms:

    .CaseN().Of(value1).Or(value2).Or(value3)...Do(value => func resulting in a T)
    .CaseN().Where(value => boolean expression).Do(value => func resulting in a T)

`CaseOf<type>()` can likewise take those optional guards:

    .CaseOf<type>().Of(value1).Or(value2).Or(value3)...Do(value => func resulting in a T)
    .CaseOf<type>().Where(value => boolean expression).Do(value => func resulting in a T)

Multiple `Case1()`, `Case2()`, `Case3()`, `Case4()` and `CaseOf<type>()` expressions may be defined. Each is compared in turn again that type's value (assume there is one) until a match is found. The function is then invoked and no further matching occurs.

The `Else` function is used if no match was found. The union itself is passed as a parameter to the associated function.

**If no match is found, and no `Else()` defined, a `SuccincT.PatternMatchers.NoMatchException` will be thrown**

**If `CaseOf<type>` is used, with `type` being different to both `T1` and `T2`, a `SuccincT.PatternMatchers.InvalidCaseOfTypeException` will be thrown** 

For further details see the [pattern matching options guide](PatternMatchingUnions).

### Imperative Use ###
As an alternative to using an union in a functional style, its value can be directly accessed by more traditional, imperative style C# code. Three read-only properties are provided for this purpose:

#### Value ####

````csharp
public TResult Value<TResult>()
````

Returns the value of the union directly. If the value of the union is not of the `TResult` type, an `InvalidOperationException` will be thrown.

#### Case ####

````csharp
public Variant Case { get; }
````
Returns `Variant.Case1` if the value is of `T1`; `Variant.Case2` if the value is of `T2`; `Variant.Case3` if the value is of `T3`; or `Variant.Case4` if the value is of `T4`.

#### Case1 ####

````csharp
public T1 Case1 { get; }
````

If `Case` is `Variant.Case1`, this will return the value held by the union. Otherwise an `InvalidOperationException` will be thrown.


#### Case2 ####

````csharp
public T2 Case2 { get; }
````

If `Case` is `Variant.Case2`, this will return the value held by the union. Otherwise an `InvalidOperationException` will be thrown.

#### Case3 ####

````csharp
public T3 Case3 { get; }
````

If `Case` is `Variant.Case3`, this will return the value held by the union. Otherwise an `InvalidOperationException` will be thrown.

#### Case4 ####

````csharp
public T4 Case4 { get; }
````

If `Case` is `Variant.Case4`, this will return the value held by the union. Otherwise an `InvalidOperationException` will be thrown.

#### HasValueOf\<T> ###

```csharp
public bool HasValueOf<T>()
```

For the current case, `Case1`, `Case2`, `Case3` or `Case4`, if that case's type matches `T` then the result is `true`; otherwose it's `false`. For example,
```csharp
var union = new Union<int, string, Plants, Foods>(2);
var hasInteger = union.HasValueOf<int>(); // hasInteger will be true
```

