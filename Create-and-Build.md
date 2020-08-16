AutoFixture gives its users the ability to quickly create anonymous variables or to customize how they are created, totally or partially.

The snippets below will be based on the following custom type
```csharp
public class Person
{
    public string FirstName { get; set; }

    public string MiddleName { get; set; }

    public string LastName { get; set; }

    public DateTime DateOfBirth { get; set; }

    public Pet[] Pets { get; set; } = Array.Empty<Pet>();
}

public class Pet { ... }
```

## `Create`

The `Create` method is responsible for initiating the construction of the requested type. When invoked, AutoFixture will use all current customizations and default configurations.

```csharp
var message = fixture.Create<string>();

Assert.That(message, Is.Not.Empty);
```

AutoFixture supports also complex types, even when not part of the BCL.

```csharp
var person = fixture.Create<Person>();

Assert.That(person.FirstName, Is.Not.Null);
Assert.That(person.LastName, Is.Not.Null);
```

## `Build`

Before creating the object, the Build method can be used to add one-time customizations to be used for the creation of the next variable. Once the object is created, the customizations are lost

```csharp
var customizedPerson = fixture.Build<Person>()
                              .With(p => p.FirstName, "John")
                              .Create();

var anotherPerson = fixture.Create<Person>();

Assert.That(customizedPerson.FirstName, Is.EqualTo("John"));
Assert.That(anotherPerson.FirstName, Is.Not.EqualTo("John"));
```

As shown in the snippet, `Build` is used to initiate the fluent Customization API. This API is composed by many methods.

### `OmitAutoProperties`

`OmitAutoProperties` disables the assignment of values to properties.

```csharp
var person = fixture.Build<Person>()
                    .OmitAutoProperties()
                    .Create();

Assert.That(person.FirstName, Is.Null);
Assert.That(person.LastName, Is.Null);
```

### `With` 

The `With` construct allows the customization of writeable properties and public fields.

There are different overloads, each with its own use case and semantic.

#### No value specified
This overload is used to signal AutoFixture that the selected property should receive a value even if property generation was disabled earlier for the whole type with `OmitAutoProperties()` or by setting the `OmitAutoProperties` property of the fixture to `false`.
```csharp
var person = fixture.Build<Person>()
                    .OmitAutoProperties()
                    .With(p => p.FirstName)
                    .Create();

Assert.That(person.FirstName, Is.Not.Null);
Assert.That(person.LastName, Is.Null);
```

#### With a specified value
This overload is used to assign a specific value to the selected property.
```csharp
var person = fixture.Build<Person>()
                    .With(p => p.FirstName, "John")
                    .Create();

Assert.That(person.FirstName, Is.EqualTo("John"));
```

#### With a parameterless factory method
This overload is used to provide a lazily-evaluated factory method used to generate the value of the property
```csharp
var person = fixture.Build<Person>()
                    .With(p => p.DateOfBirth, () => DateTime.Today)
                    .Create();
```

#### With a factory method with parameter
This overload is used to provide a lazily-evaluated factory method used to generate the value of the property. Unlike the previous overload, AutoFixture will create and provide an instance of the requested argument type.
```csharp
var person = fixture.Build<Person>()
                    .With(p => p.FirstName, (int ordinal) => $"John {ordinal}")
                    .Create();
```

### `Without`

The `Without` construct can be used to disable the generation of the value for a specific property without affecting other properties.

```csharp
var person = fixture.Build<Person>()
                    .Without(p => p.MiddleName)
                    .Create();

Assert.That(person.MiddleName, Is.Null);
``` 

Please notice the difference between `Without` and `With(null)`: the first skips the selected properties (leaving the default value) whilst the second assigns it a `null`.

```csharp
var person1 = fixture.Build<Person>()
                     .Without(p => p.Pets)
                     .Create();

Assert.That(person1.Pets, Is.Not.Null.And.Empty);

var person2 = fixture.Build<Person>()
                     .With(p => p.Pets, null as Pet[])
                     .Create();

Assert.That(person2.Pets, Is.Null);
```

Also, since delegates can be null too, developers need to cast null to the type of the property to help the compiler picking the right overload.

