Moq is a mocking framework built to facilitate the testing of components with dependencies. 

Its API is built around lambda constructs to ensure tests are strongly typed, easy to read and quick to write. It also provides a string-based API to mock protected methods.

There is an exhaustive Quickstart page available [here](https://github.com/Moq/moq4/wiki/Quickstart) for quick reference.

This is a typical usage of Moq
```csharp
[Test]
public void Ping_invokes_DoSomething()
{
    // ARRANGE
    var mock = new Mock<IFoo>();
    mock.Setup(p => p.DoSomething(It.IsAny<string>())).Returns(true);
    var service = new Service(mock.Object);

    // ACT
    service.Ping();

    // ASSERT
    mock.Verify(p => p.DoSomething("PING"), Times.Once());
}
```

The snippet shows the most traditional way of using Moq to create dependency-free unit tests.
- Initially, a new mock is created by specifying the mocked type using the generic syntax. 
- Next, the mock is configured by using the method Setup to specify incoming parameters and return values.
- Once the mock is configured, the mocked object can be accessed or fed to the system under test's constructor using the Object property.
- Finally, once the system under test has been exerted, we can use the Verify method to verify that the expected call had actually happened.

Note: at the time of writing the latest version of Moq is the 4.14 but a 5.0 is in the writing.