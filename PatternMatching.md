## Pattern Matching ##
#### Succinc\<T\> pattern matching guide ####
----------
#### Introduction ####
Succinc\<T\>'s pattern matching features are heavily inspired by (ie, shamelessly stolen from) pattern matching in F#. As such, some of this guide may simply re-use F# examples from various pattern matching tutorials, attributing them as it goes. 

One significant different between Succinc\<T\>'s pattern matching and F#'s is what happens when a case isn't covered. F# will give you a compiler error. Succinc\<T\> can't do this and so instead will throw a `NoMatchException` if no match is made when evaluated.

#### Topics ####
This pattern matching guide is split into the following sections:

- [Pattern matching on `Union<T1, T2>`, `Union<T1, T2, T3>` and `Union<T1, T2, T3, T4>`](PatternMatchingUnions).
- [Pattern matching on `Option<T>`](PatternMatchingOptions)
- [Pattern matching on `ValueOrError`](PatternMatchingValueOrError)
- [Pattern matching on all other types](PatternMatchingOtherTypes)
