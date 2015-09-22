## Succinc\<T\> ##
#### Version history ###
----------
Details of previous releases of Succinc\<T\>:

**v1.3.2**

1. Fix for bug [Union<T1, T2> comparisons are broken](https://github.com/DavidArno/SuccincT/issues/1) 
2. Fix for bug [value equality for Union\<T1, T2, T3\> and Union\<T1, T2, T3\> hasn't been implemented](https://github.com/DavidArno/SuccincT/issues/2)

**v1.3.0**

1. `Union<T1,T2,T3,T4>` now supports pattern matching.
2. For patterns that return a value (and thus invoke a `Func<>` on match) now support both lambdas/methods and simple expressions for both `Do` and `Else`. See the new [Pattern Matching Section of the wiki](PatternMatching) for more details.
3. Simple union creator factories have been implemented that require the type parameters for multiple unions of the same type to be specified just once. Please see the [Union Creator wiki page](UnionCreators) for more info (don't worry, no singletons or service locators were used in creating this feature!).
4. Various code improvements, including trying to consistently using `TResult` instead of `TReturn` and better comments.
5. The wiki has been significantly expanded. This isn't strictly part of the release, but is published at the same time.
6. Finally, I have remembered to tag the git repos for both the code and the wiki with 1.3.0, so in future I'll know what changed after the release.

**v1.2.0**

1. **Breaking change:** Previously, the partial application functionality was incorrectly referred to as *functional composition*. The code and docs have been updated to use the correct term. This has involved a change of namespace and method name for partial applications. Whilst Succinc\<T\> aims to adopt semantic versioning, those rules have been broken here. The user base is still small as is assumed to be composed of early adopters who are prepared to fix code broken by this change. To fix affected code:

	a. Change `SuccincT.FunctionalComposition` namespace imports to `SuccincT.PartialApplications`.
	b. Change all `xx.Compose(...)` occurances to `xx.Apply(...)`
    c. Change all `xx.TailCompose(...)` occurances to `xx.TailApply(...)`

2.  Tail-application functionality has been expanded to support methods with optional tail parameters (which do not match the `Action` delegates).

The [Succinc\<T\> pattern matching guide](PatternMatching) now contains an overview on how to use partial applications. The API docs are still to do.

**v1.1.0**

1. Improved behaviour for `Do()` and `Else()` in patterns. Previously, these had to be lambdas, even if the value wasn't required. Now, simple expressions are supported too.
2. The functional composition aspects of Succinc\<T\> have been expanded to support tail composition. This whole area needs proper documentation, which will appear soon.
 
**v1.0.0**
This was the initial release.
 