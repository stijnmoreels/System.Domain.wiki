## Domain Specification

The library has a static class called `Spec` that represents some functionality to define your own domain validation in your models.
The available methods are:

* `NotNull(value)`
* `IsTrue(value)`
* `IsFalse(value)`
* `Matches(value, pattern)`
* `ExclusiveBetween(value, min, max)`
* `InclusiveBetween(value, min, max)`
* `And(left, right)`
* `Or(left, right)`

With these methods, you can already define some complex validations.

### Validate Person's Age

Let's say we want to validate if the age of a person matches the following criteria:

* Is not `null`
* Is between `0` and `100` years (inclusive)

We could write is like `age != null && min <= age && age <= max` of course. Although this works perfectly fine, we could write it more declaritivly with the `Spec` class like this:

```csharp
NotNull(age)
    .And(age.InclusiveBetween(0, 100))
```

### Validate Person's Name

If we want to validate, not only the age of a person but also the name with the follwing criteria:

* Is not `null`
* Matches alphabetic chars and/or dots and/or spaces

We could write it explictly like:

```csharp
var regex = new Regex("^[a-zA-Z\\. ]+$");
name != null && regex.IsMatch(name)
```

But this is exactly what the `Matches(value, pattern)` method does for us:

```csharp
NotNull(name)
    .And(name.Matches("^[a-zA-Z\\. ]+$"));
```

### Combine!

For completion, let's combine them:

```csharp
NotNull(name)
    .And(NotNull(age))
    .And(age.ExclusiveBetween(0, 100))
    .And(name.Matches("^[a-zA-Z\\. ]+$"))
```

To have a declaritive way of defining **Domain Invariants** of your models!
