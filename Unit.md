## Unit ##

**`SuccincT.Functional.Unit`**

Singleton value class that encapsulates the `unit` value used by Succinc\<T\> to convert between `Action` and `Func` expressions.

----------

**`Unit.unit`**
The sole implemented value of `Unit`. This value is returned by the [`ToUnitFunc` methods](ActionFuncConversions). It is unlikely that you'll not to access this value directly, but it's publicly exposed in case you do.

***`Unit.Ignore<T>(T anything)`**
A static method that accepts any value and does nothing with it. This can be used to explicitly ignore the resultant value from a pure function or eg a ternary expression). See the [`Action`/`Func` Conversions guide](ActionFuncConversions) for more details.

