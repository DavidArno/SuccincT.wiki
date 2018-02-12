## Pattern Matching ##
#### Succinc\<T\> pattern matching guide: Options ####
----------
#### Introduction ####
This pattern matching guide is split into the following sections:

- [Pattern matching on discriminated unions](PatternMatchingUnions).
- Pattern matching on options - Covered here.
- [Pattern matching on Success\<T\>](PatternMatchingSuccess)
- [Pattern matching on tuples](PatternMatchingTuples)
- [Pattern matching on `ValueOrError`](PatternMatchingValueOrError)
- [Type-based pattern matching for all other types](PatternMatchingOtherTypesByType)
- [Value-based pattern matching on all other types](PatternMatchingOtherTypes)



An [`Option<T>`](Option_T_) can contain some value of `T`, or [`None`](None). Pattern matching on options therefore consists of matching values, via `Some()` and matching nothing, via `None()`.

### Syntax ###
The generalised syntax for option patterns can be expressed using BNF-like syntax. As with all Succinc\<T\> pattern matching cases, there are two types of match. Firstly, matching and returning a value:

    result = {option}.Match<{result type}>()
                     [SomeExpression | NoneExpression ]...
                     [ElseExpression]
                     .Result();

    SomeExpression ==>
        .Some().Do({value} => {result type expression}) |
        .Some().Do({result type expression}) |
        .Some() [WithExpression|WhereExpression]...

    NoneExpression ==>
        .None().Do({result type expression})

    WithExpression ==> 
	    .With({value})[.Or({value})]... .Do({value} => {result type expression}) |
        .With({value})[.Or({value})]... .Do({result type expression})

    WhereExpression ==>
        .Where({item} => {boolean expression}).Do({value} => {result type expression}) |
        .Where({item} => {boolean expression}).Do({result type expression})
	
    ElseExpression ==>
        .Else({option} => {result type expression}) |
        .Else({result type expression})
                  
And the alternative is a match that invokes a void expression (ie, an `Action<{item type}>`):

    {option}.Match()
            [SomeExpression | NoneExpression ]...
            [ElseExpression]
            .Exec();

    SomeExpression ==>
        .Some().Do({value} => {action on value}) |
        .Some() [WithExpression|WhereExpression]...

    NoneExpression ==>
        .None().Do({parameterless action})

    WithExpression ==> 
	    .With({value})[.Or({value})]... .Do({value} => {action on value})

    WhereExpression ==>
        .Where({item} => {boolean expression}).Do({value} => {action on value})
	
    ElseExpression ==>
        .Else({option} => {action on option}) |
        .IgnoreElse()

To explain the above syntax:

- `{}` denotes a non-literal, eg `{void expression}` could be the empty expression, `{}`, or something like `Console.WriteLine("hello")`.
- Items in `[]` are optional.
- `|` is `or`, ie `[x|y]` reads as "an optional x or y". 
- `...` after `[x]` means 0 or more occurrences of x.
- `==>` is a sub-rule, which defines the expression on the left of this symbol.

### Basic Usage ###
The most basic form is matching on there being a value or not:

``` csharp
public static bool ContainsValue(Option<int> data)
{
    return data.Match()
               .Some().Do(x => true)
               .None().Do(x => false)
               .Result();
}

public static void PrintOption(Option<int> data)
{
    data.Match()
        .Some().Do(Console.WriteLine)
        .None().Do(() => { })
        .Exec();
}
``` 
In `ContainsValues`, we test against `Some()` and `None()` to return true/false accordingly. In the second case, we test against  `Some()` and `None()` once more, and invoke an action depending on the option's state. If there's a value, we print it, otherwise nothing occurs (other than `() => { }` being executed, which does nothing.

In both cases, we have used both `Some()` and `None()`, but we could optionally use `Else()`:

``` csharp
public static bool ContainsValue(Option<int> data)
{
    return data.Match()
               .Some().Do(x => true)
               .Else(x => false)
               .Result();
}

public static void PrintOption(Option<int> data)
{
    data.Match()
        .Some().Do(Console.WriteLine)
        .Else(() => { })
        .Exec();
}
``` 
`Else()` or `IgnoreElse()` is invoked if there is no match from any specified `Some()` or `None()` expressions.

One further change can be made to the functional example. We are supplying a parameter, `x`, which isn't then used. In this case, we can dispense with the lambda and just specify the return value:

``` csharp
public static bool ContainsValue(Option<int> data)
{
    return data.Match()
               .Some().Do(true)
               .Else(false)
               .Result();
}
````

### Matching Individual Values ###
The previous examples just matched an option with any value. We might want to match specific values though. We have two choices here: using `Or()` and `Where()`.

Firstly, using `Or` we could write a method to print whether the value is 1, 2 or 3, and do nothing when it has no value:  

``` csharp
public static void OneToThreeReporter(Option<int> data)
{
    data.Match()
        .Some().Of(1).Or(2).Or(3).Do(Console.WriteLine)
        .Some().Do(i => Console.WriteLine("{0} isn't 1, 2 or 3!", i))
        .None().Do(() => { })
        .Exec();
}
```

If we want to check a range of values, we can use `Where`:

``` csharp
public static string NumberNamer(Option<int> data)
{
    var names = new[] {"One", "Two", "Three", "Four", "Five", 
					   "Six", "Seven", "Eight", "Nine"};
    return data.Match<string>()
               .Some().Where(i => i >= 1 && i <= 9).Do(i => names[i-1])
               .Some().Do(x => x.ToString())
               .None().Do("None")
               .Result();
}
```

### Match Order ###
So far, we have only considered distinct match patterns, ie where there is no overlap. In many cases, more than one `Some()` pattern will be required and the match patterns may overlap. The following function highlights this:

``` csharp
public static string OddOrPositive(Option<int> value)
{
    return value.Match<string>()
                .Some().Where(x => x % 2 == 1).Do(i => string.Format("{0} is odd", i))
                .Some().Where(x => x > 0).Do(i => string.Format("{0} is positive", i))
                .None().Do(_ => "No value")
                .Else(i => string.Format("{0} is neither odd, nor positive"))
                .Result();
}
```
Clearly in this situation, all positive odd integers will match both `Where` clauses. The matching mechanism tries each match in the order specified and stops on the first match. So `OddOrPositive(Option<int>.Some(1))` will return `1 is odd`, rather than `1 is positive`.

 