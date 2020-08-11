Assertions are central to unit testing in any of the xUnit frameworks, and NUnit is no exception. NUnit provides a rich set of assertions as static methods of the Assert class.

If an assertion fails, the method call does not return, and an error is reported. If a test contains multiple assertions, any that follow the one that failed will not be executed. For this reason, it's usually best to try for one assertion per test.

NUnit supports two models to write assertions: [Constraint model](https://github.com/nunit/docs/wiki/Constraint-Model) and [Classic model](https://github.com/nunit/docs/wiki/Classic-Model). In the latest versions the Classic model has been reimplemented using the newer Constraint model and will not receive new features. For this reason, we will focus on the Constraint model.

The Constraint model is built around the statement `Assert.That(actualValue, constraint)` where constraint is an object implementing the `IResolveConstraint` interface. Furthermore, NUnit provides many helper methods aiming at creating a fluent expression.

Here are some examples of assertions builts using the constraints model
- `Assert.That(result, Is.EqualTo(42))`
- `Assert.That(result, Is.GreaterThan(0))`
- `Assert.That(result, Is.Not.Null)`
- `Assert.That(result, Is.False)`

`That` supports multiple overloads that allow to specify the message to be returned in case of failure and more.

[Here is a list of all built-in constraints available in NUnit.](https://docs.nunit.org/articles/nunit/writing-tests/constraints/Constraints.html)