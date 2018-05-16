## `Copy`/`With` functions ##

----------

C# does not have a mechanism to handle immutable objects. Of course, you can use `struct` keyword to create structures that are immutables by default but it becomes difficult to manage with nested properties/struct.

However, if you look at a functional language like F#, it provides the `with` keyword that allows you to create an immutable object from an existing object by mutating only the subset of properties to change.

#### `Copy` methods ####

The `Copy()`/`TryCopy()` provides a way to create an immutable object using the same properties of an existing. Its equivalent in C# is a copy constructor.

```cs
var firstCar = new Car {Constructor = "Ford", Color = "Black", CreationDate = new DateTime(1908, 10, 1)};
var secondCar = firstCar.Copy(); // you can copy the object this way
var thirdCardOption = firstCar.TryCopy(); // or you can try if the source object can be null
```

#### `With` methods ####

The `With()`/`TryWith()` provides a way to create an immutable object by copying properties of an existing object and updating some properties in the object. Its equivalent in C# could look like a copy constructor with optional parameters (properties to update). It is inspired by the `with` keyword in F#.

```cs
var firstCar = new Car {Constructor = "Ford", Color = "Black", CreationDate = new DateTime(1908, 10, 1)};
var secondCar = firstCar.With(new { Color = "Red" }); // you can create a new object this way
var thirdCardOption = firstCar.TryWith(new { Color = "Red" }); // or you can try if the source object can be null
```