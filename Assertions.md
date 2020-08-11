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

## Comparing values
Asserting equality between two values is less intuitive than one would think because several aspects need to be taken in consideration.

By default, the `EqualConstraint`  uses the closest override of the `Object.Equals` method.

When comparing numeric types, developers can use the methods `Within` to specify the tolerance, both in absolute and relative terms. Comparison constraints like `GreaterThan`, `GreaterOrEqualThan`, `LessThan` and `LessOrEqualThan` also expose the `Within` methods.

When comparing strings, developers can use `IgnoreCase` to perform a case-insensitive comparison.

If that is not enough, the developer can specify how the equality check is performed by using the method Using to specify a comparer.

The comparer can be
- An instance of a class implementing `IEquatableComparer` or `IEquatableComparer<T>`
- An instance of a class implementing `IComparer` or `IComparer<T>`
- An instance of a class inheriting from `Comparison<T>`
- A `Func<T, T, bool>` delegate

[Here is the official documentation regarding the EqualConstraint.](https://docs.nunit.org/articles/nunit/writing-tests/constraints/EqualConstraint.html)

Finally, the `SameAsConstraint` checks that the two variables are referencing the same object.

[Here is the official documentation regarding the SameAsConstraint.](https://docs.nunit.org/articles/nunit/writing-tests/constraints/SameAsConstraint.html)

## Expecting exceptions
Sometimes we expect our code to throw an exception under given conditions.

As for normal assertions, NUnit provides several utilities to test whether the system under test throws an exception.

Following the Constraint model showed earlier, developers can use overloads of the `That` method to assert the expected behavior.

The two basic overloads that will be used in this scenario are:
- `That(TestDelegate, IResolveConstraint)`
- `That(AsyncTestDelegate, IResolveConstraint)`

`TestDelegate` and `AsyncTestDelegate` simply represent any synchronous and asynchronous action.

Additionally, NUnit provides helper methods aiming at describing the expected exception in a fluent manner.
Here are some examples:
- `Assert.That(() => sut.DoSomething(null), Throws.ArgumentNullException)`
- `Assert.That(() => sut.DoSomething(""), Throws.ArgumentException)`
- `Assert.That(() => sut.DoSomethingElseAsync(), Throws.TypeOf<MyCustomException>())`

