## Pipe Operators ##
#### Basic parameter piping ####
----------
### Introduction to pipe operators ###
Consider the following sentence:

> Pass the number, one, into function, f, then pass the result to function, g.

Normally, in C#, we must write this back to front, in the following form:

````csharp
f(g(1));
````

The idea of the forward pipe operator, is that it allows the above to be written in code in the same way that it would be expressed in English. Using F# notation, this would be:

````fsharp
1 |> f |> g
````

C# doesn't support defining new operators, so Succinc\<T\> implements this with the `Into` extension method, in `SuccincT.Functional.PipeExtensions`. So the above code can now be written as:

````csharp
1.Into(f).Into(g);
```` 

For now, that is the extent of this feature, as I'm awaiting C# 7, with its tuple support, before providing the ability to pipe multiple parameters into a method.


