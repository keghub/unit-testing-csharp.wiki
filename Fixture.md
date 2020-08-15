Despite its complex architecture, AutoFixture exposes a very simple programming interface wrapped by the `Fixture` type.

A `Fixture` uses a graph of `ISpecimenBuilder`s to serve requests to create auto-generated values (also known as Specimens or [Anonymous Variables](http://blogs.msdn.com/b/ploeh/archive/2008/11/17/anonymous-variables.aspx)).

Developers can use its parameterless constructor to obtain an instance based on the default configuration. This configuration includes the wiring for the different parts of the framework and configurations for the most common types of the BCL.

`Fixture` implements the `IFixture` interface that exposes all common operations and properties available.

## Properties of `IFixture`
`IFixture` exposes the following properties
- `Behaviors`: a list of decorators whose execution wraps the execution of each builder
- `Customizations`: a list of customizations that are used to create values before using default builders
- `ResidueCollectors`: a collection of builders to be used as fallback in case no default builder nor customization was able to serve the request
- `OmitAutoProperties`: specifies whether properties should receive a value, default is `false`.
- `RepeatCount`: specifies the amount of items to be added when creating a collection, default is `3`.

## Methods of `IFixture`
- `Build<T>()`: initiates the creation of an instance of the given type ignoring all prior customizations
- `Customize<T>()`: customizes the creation algorithm for all instances of a given type 
- `Customize()`: applies a customization to the current `Fixture`

## Extension methods
On top of the methods above, several extension methods are defined on the `IFixture` type. These extension methods are all built on the basic operations exposed by `IFixture`. The most important ones will be presented in depth later on.

[Here you can have a glance at the internal architecture of AutoFixture](https://github.com/AutoFixture/AutoFixture/wiki/Internal-Architecture)