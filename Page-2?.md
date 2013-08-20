###The Tests

Let's start by adding a new project. I use ClassLibrary and name suggest the name UnitTests. In a multi-project solution, I recommend using [projectName].UnitTests.

The simple test class:

```csharp

namespace UnitTests
{
    [TestClass]
    public class BadIdeaTests
    {
        [TestInitialize]
        public void SetupTests()
        {
            
        }
    }
}
```


Now lets add a very simple test:

```csharp
[TestMethod]
public void BadIdeaIntegrationTest()
{
      //Coverage is good, but lets get that await
      var badIdeaClass = new BadIdea();
      var result = badIdeaClass.GetNewBadIdea();
      Assert.IsInstanceOfType(result,typeof(string));
}

```

If we run this test, and checkout the code coverage, we should be at 68% for line coverage.