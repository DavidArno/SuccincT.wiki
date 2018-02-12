## Pattern Matching ##
#### Succinc\<T\> pattern matching guide ####
----------
#### Introduction ####
Succinc\<T\>'s pattern matching features are heavily inspired by (in other words, shamelessly stolen from) pattern matching in F#. As such, some of this guide may simply re-use F# examples from various pattern matching tutorials, attributing them as it goes. 

One significant different between Succinc\<T\>'s pattern matching and F#'s is what happens when a case isn't covered. F# will give you a compiler error. Succinc\<T\> can't do this (yet - though Succinc\<T\> analysers that test this are being considered for a future release) and so instead will throw a `NoMatchException` if no match is made when evaluated at runtime.

#### Topics ####
This pattern matching guide is split into the following sections:

- [Pattern matching on collections](PatternMatchingCollections).
- [Pattern matching on discriminated unions](PatternMatchingUnions).
- [Pattern matching on options](PatternMatchingOptions)
- [Pattern matching on Success\<T\>](PatternMatchingSuccess)
- [Pattern matching on tuples](PatternMatchingTuples)
- [Pattern matching on `ValueOrError`](PatternMatchingValueOrError)
- [Type-based pattern matching for all other types](PatternMatchingOtherTypesByType)
- [Value-based pattern matching on all other types](PatternMatchingOtherTypes)
