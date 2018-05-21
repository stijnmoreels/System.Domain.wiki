## Read-Once Object

Read-Once objects are useful to make sure that sensitive information is only been read once. A password is a good example of this.
The library contains a static class called `ReadOnce` that you can use to wrap your sensitive information.

Following example shows this for a password:

```csharp
// Gets the password from somewhere...
string password = GetPassword();
Func<Maybe<string>> readOncePassword = ReadOnce.Wrap(password);

Console.WriteLine(readOncePassword());
// Just<string>: P@ssw0ord!

Console.WriteLine(readOncePassword());
// Nothing<string>
Console.WriteLine(readOncePassword());
// Nothing<string>
```

> The result type is a `Maybe<T>`, for more information about the `Maybe<T>` type see the [System.Functional](https://github.com/stijnmoreels/System.Functional) package.
