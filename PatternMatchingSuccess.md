## Pattern Matching ##
#### Succinc\<T\> pattern matching guide: Success\<T\> ####
----------
#### Introduction ####
This pattern matching guide is split into the following sections:

- [Pattern matching on discriminated unions](PatternMatchingUnions).
- [Pattern matching on options](PatternMatchingOptions)
- Pattern matching on `Success<T>` - Covered here.
- [Pattern matching on tuples](PatternMatchingTuples)
- [Pattern matching on `ValueOrError`](PatternMatchingValueOrError)
- [Type-based pattern matching for all other types](PatternMatchingOtherTypesByType)
- [Value-based pattern matching on all other types](PatternMatchingOtherTypes)



A [`Success<T>`](Success_T_) can contain some error of `T`, or `true` (`success`). Pattern matching on successes therefore consists of matching error values, via `Error()` and matching `success`, via `Success()`.

### Syntax ###
The generalised syntax for success patterns can be expressed using BNF-like syntax. As with all Succinc\<T\> pattern matching cases, there are two types of match. Firstly, matching and returning a value:

    result = {success}.Match<{result type}>()
                      [ErrorExpression | SuccessExpression ]...
                      [ElseExpression]
                      .Result();

    ErrorExpression ==>
        .Error().Do({value} => {result type expression}) |
        .Error().Do({result type expression}) |
        .Error() [WithExpression|WhereExpression]...

    SuccessExpression ==>
        .Success().Do({result type expression})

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

    {success}.Match()
             [ErrorExpression | SuccessExpression ]...
             [ElseExpression]
             .Exec();

    ErrorExpression ==>
        .Error().Do({value} => {action on value}) |
        .Error() [WithExpression|WhereExpression]...

    SuccessExpression ==>
        .Success().Do({parameterless action})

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
public static bool ContainsError(Success<int> data)
{
    return data.Match()
               .Error().Do(_ => true)
               .Success().Do(() => false)
               .Result();
}

public static void PrintSuccess(Success<int> data)
{
    data.Match()
        .Error().Do(Console.WriteLine)
        .Success().Do(() => { })
        .Exec();
}
``` 
In `ContainsError`, we test against `Error()` and `Success()` to return true/false accordingly. In `PrintSuccess`, we test against  `Error()` and `Success()` once more, and invoke an action depending on the success' state. If there's an error, we print it, otherwise nothing occurs (other than `() => { }` being executed, which does nothing.

In both cases, we have used both `Error()` and `Success()`, but we could optionally use `Else()`:

``` csharp
public static bool ContainsError(Success<int> data)
{
    return data.Match()
               .Error().Do(_ => true)
               .Else(_ => false)
               .Result();
}

public static void PrintSuccess(Success<int> data)
{
    data.Match()
        .Error().Do(Console.WriteLine)
        .Else(() => { })
        .Exec();
}
``` 
`Else()` or `IgnoreElse()` is invoked if there is no match from any specified `Error()` or `Success()` expressions.

One further change can be made to the functional example. We are supplying a parameter, `_`, which isn't then used. In this case, we can dispense with the lambda and just specify the return value:

``` csharp
public static bool ContainsError(Success<int> data)
{
    return data.Match()
               .Error().Do(true)
               .Else(false)
               .Result();
}
````

### Matching Individual Values ###
The previous examples just matched a `Success<T>` with any value. We might want to match specific errorss though. We have two choices here: using `Or()` and `Where()`.

Firstly, using `Or` we could write a method to print whether the error is 1, 2 or 3, and do nothing when it is a `success`:

``` csharp
public static void OneToThreeReporter(Error<int> data)
{
    data.Match()
        .Error().Of(1).Or(2).Or(3).Do(Console.WriteLine)
        .Error().Do(i => Console.WriteLine("{0} isn't 1, 2 or 3!", i))
        .Success().Do(() => { })
        .Exec();
}
```

If we want to check a range of values, we can use `Where`:

``` csharp
public static string ErrorNumberNamer(Error<int> data)
{
    var names = new[] {"Fatal", "Error", "Warning", "Info", "Debug"};
    return data.Match<string>()
               .Error().Where(i => i >= 1 && i <= 4).Do(i => names[i-1])
               .Error().Do(x => $"Unknown error: {x}")
               .Success().Do("Success")
               .Result();
}
```

### Match Order ###
So far, we have only considered distinct match patterns, ie where there is no overlap. In many cases, more than one `Error()` pattern will be required and the match patterns may overlap. The following function highlights this:

``` csharp
public static string OddOrPositive(Error<int> value)
{
    return value.Match<string>()
                .Error().Where(x => x % 2 == 1).Do(i => string.Format("{0} is odd", i))
                .Error().Where(x => x > 0).Do(i => string.Format("{0} is positive", i))
                .Success().Do(_ => "No error")
                .Else(i => string.Format("{0} is neither odd, nor positive"))
                .Result();
}
```
Clearly in this situation, all positive odd integers will match both `Where` clauses. The matching mechanism tries each match in the order specified and stops on the first match. So `OddOrPositive(Success.CreateFailure(1))` will return `1 is odd`, rather than `1 is positive`.

 