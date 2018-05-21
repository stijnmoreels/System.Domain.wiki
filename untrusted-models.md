## Untrusted Models

When communicating with the outside world, we often find ourselves using default models like `int`, `string`, `byte`, ... These models represents the most general form of the type you're needing, but it's very rare that these models represents models in your specific domain.

Positive integers could best be represented by a model that validates on this rule and not by a model that allowes non-valid inputs.
If we would use these default, non-validated models in our application; you end up with checking them for the right values in each method call and you're nevery 100% sure that the incoming `int` for example is a positive int.

This package contains also a way to indicate that the incoming model is not validated yet. This could be done by using the `Untrusted<T>` model. This model just wraps the incoming value, and the only way to unwrap it is to send a validator with it.

Following example tries to validate the age of a person:

```csharp
// Get's the age (positive int representation) of somewhere...
int x = GetAge();
Untrusted<int> y = Untrusted.Wrap(x);

Maybe<PositiveInt> result = y.Unwrap(PositiveInt.Maybe);
```
