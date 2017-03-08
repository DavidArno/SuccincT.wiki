## Either\<T1, T2\> ##

**SuccincT.Unions.Either\<T1, T2>**

Provides a union of types `T1` and `T2`. Either contains a `T1` value, or a `T2` value; never both or neither.

----------

### Construction ###
Instances of `Either<T1, T2>` are either created via the overloaded constructor. Because "either" unions can be directly created, `T1` and `T2` must be of sufficiently different types for the compiler to be able to choose the correct constructor.

#### Creation via constructors ####
````csharp
    public Either(T1 value)
````
````csharp
    public Either(T2 value)
````

Using constructors,"either" union instances are created just like any other class:
````csharp
var e1 = new Either<int, string>(1);
var e2 = new Either<int, string>("2");
````
### Equality ###
Whilst `Union<T1, T2>` is a class, not a struct, it overrides both `Equals` and the `==` & `!=` operator pair to provide value-based equality, as demonstrated by the following code:

````csharp
var a = new Either<int, string>(1);
var b = new Either<int, string>(1);
var c = new Either<int, string>("2");
var d = new Either<int, string>("2");

// The following expressions are all true
a == a
a == b
a != c
b != d
c == d
a.Equals(b)
c.Equals(d)
````

### Functional Use ###
Pattern matching hasn't yet been implemented for `Either<T1,T2>`.

### Imperative Use ###
As an alternative to using an union in a functional style, its value can be directly accessed by more traditional, imperative style C# code. Three read-only properties are provided for this purpose:

#### IsLeft ####

````csharp
public bool IsLeft { get; }
````
Returns `true` if the value is of `T1`; otherwise it returns `false`.

#### Left ####
```cs
public T1 Left { get; }
```

If `IsLeft` is `true`, this will return the `T1` value held by the "either" union. Otherwise an `InvalidOperationException` will be thrown.

#### Right ####
```cs
public T2 Right { get; }
```

If `IsLeft` is `false`, this will return the `T2` value held by the "either" union. Otherwise an `InvalidOperationException` will be thrown.

