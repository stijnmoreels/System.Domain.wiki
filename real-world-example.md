## Real World Example: Serialization to Domain Model

In this example we will serialize a model (`Person`) from XML to our **Domain Model**.
It's a common practice to use the same model, using language primitive for representing a domain is a very bad approach from both a modelling and security view.

### XML Person Class

The following class is used for the serialization:

```csharp
[Serializable]
[DesignerCategory("code")]
[XmlType(AnonymousType = true)]
[XmlRoot(ElementName = "Person", Namespace = "", IsNullable = false)]
public class PersonXml
{
    [XmlElement("Name")]
    public string NameXml { get; set; }

    [XmlIgnore]
    public Untrusted<string> Name => Untrusted.Wrap(NameXml);

    [XmlElement("Age")]
    public int AgeXml { get; set; }

    [XmlIgnore]
    public Untrusted<int> Age => Untrusted.Wrap(AgeXml);
}
```

> Note that we alread use the `Untrusted<T>` wrapper for our language primitives so we're sure that we remind ourselves to use this type instead.

### Domain Model Person Class

The destination type, our domain model, is written as follows:

```csharp
/// <summary>
/// Model representation of a person.
/// </summary>
public class Person
{
    private Person(NonEmptyString name, PositiveInt age)
    {
        Name = name;
        Age = age;
    }

    public NonEmptyString Name { get; }

    public PositiveInt Age { get; }

    /// <summary>
    /// Creates a <see cref="Person" /> model.
    /// </summary>
    /// <param name="name"></param>
    /// <param name="age"></param>
    /// <returns></returns>
    public static Maybe<Person> Maybe(NonEmptyString name, PositiveInt age)
    {
        return NotNull(name)
            .And(NotNull(age))
            .And(() => name.Text.Matches("^[a-zA-Z\\. ]+$"))
            .And(() => age.Number.InclusiveBetween(0, 100))
            .ThenMaybe(name.TupleWith(age))
            .Select(t => new Person(t.Item1, t.Item2));
    }

    /// <summary>
    /// Creates a <see cref="Person" /> model from a serialized <see cref="PersonXml" /> model.
    /// </summary>
    /// <param name="p"></param>
    /// <returns></returns>
    public static Maybe<Person> FromXml(PersonXml p)
    {
        return p.Name.Unwrap(NonEmptyString.Maybe)
            .Zip(p.Age.Unwrap(PositiveInt.Maybe), Maybe)
            .Flatten();
    }
}
```

As you can see, the _Factory Method_ `Maybe` of this person model has several **Domain Invariants** (validation) before we actually create the person:

* A name cannot be `null`
* An age cannot be `null`
* A name should have only alphabetic chars (lower or upper case) and/or dots and/or spaces
* An age should be in between the range of 0 and 100 years (inclusive)

These are the domain rules we have for our `Person` model, represented with the fluent API of the `Spec` class.

Now, the `FromXml` _Factory Method_ also creates a `Maybe<Person>` but takes our serialization model `PersonXml` as parameter. You can see in the implementation that we first `Unwrap` both values of the serialization model and use our other _Factory Method_ `Maybe` to actually create the `Person`.
As a result we have a `Maybe<Maybe<Person>>`, so we can flatten this with the `.Flatten()` operator.

### In Action

Now that we have both our models representing a person, we can look at how we can combine these.

```csharp
string xml =
    "<?xml version=\"1.0\" encoding=\"utf-8\"?>" +
    "<Person>" +
        "<Name>Philip K. Dick</Name>" +
        "<Age>53</Age>" +
    "</Person>";

var serializer = new XmlSerializer(typeof(PersonXml));
using (var reader = new StringReader(xml))
{
    var deserialized = (PersonXml) serializer.Deserialize(reader);
    Maybe<Person> person = Person.FromXml(deserialized);
}
```

Or, if you already familiar with the [System.Functional](https://github.com/stijnmoreels/System.Functional) package you can write it like this:

```csharp
string xml =
    "<?xml version=\"1.0\" encoding=\"utf-8\"?>" +
    "<Person>" +
        "<Name>Philip K. Dick</Name>" +
        "<Age>53</Age>" +
    "</Person>";

var serializer = new XmlSerializer(typeof(PersonXml));
Maybe<person> person =
    new StringReader(xml)
        .Use(r => (PersonXml) serializer.Deserialize(r))
        .PipeTo(Person.FromXml);
```
