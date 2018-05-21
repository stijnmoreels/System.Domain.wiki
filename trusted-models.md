## Trusted Models

This package contains some models that's frequently been used but only a very few times modelled correctly:

* `PositiveInt` represents a positive `int`. Instead of using `int` everywhere and _assume_ its value is positive, use this model.
* `NonEmptyString` represents a non-empty `string`. Instead of using `string` everywhere and _assume_ its value is neither `null` or `""`, use this model.
* `NonEmptySeq<T>` represents a non-empty `IEnumerable<T>`. Instead of using `IEnumerable<T>` everywhere and _assume_ its value contains at least a single element, use this model.

Every of these models can be initialized via two _Factory Method_'s. Following example shows how this is done for a `PositiveInt` using the `.Maybe()` call.:

> For more information about the `Maybe<T>` type, see the package: [System.Functional](https://github.com/stijnmoreels/System.Functional/)

```csharp
var x = PositiveInt.Maybe(1);
Console.WriteLine(x);

// Just<int>: 1

var y = PositiveInt.Maybe(-10);
Console.WriteLine(y);

// Nothing<int>
```

Or we could use the `Result{TOk, TError}` type for this.
Following example shows how this could be done for a `NonEmptyStirng` using the `.Result()` call.

```csharp
var x = NonEmptyString.Result("I'm not empty!");
Console.WriteLine(x);

// Ok<NonEmptyString>: NonEmptyString: I'm not empty

var y = NonEmptyString.Result(string.Empty);
Console.WriteLine(y);

// Error<NonEmptyString>: The '' String is null or empty! Please provide a non-empty string.
```
