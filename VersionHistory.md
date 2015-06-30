## Succinc\<T\> ##
#### Version history ###
----------
Details of previous releases of Succinc\<T\>:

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
 