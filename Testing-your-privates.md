It's a funny phrase. It's also a common pain point of developers, and can lead to some potentially bad practices. These are two most common answers I hear for how test private methods:

1. Don't. It's unnecessary. Just test the public methods that rely on the private methods.
2. Don't. It's impossible. Just make all of your methods public.

Seriously, there's got to be something better, right? In fact, there is: the [Microsoft.VisualStudio.TestTools.UnitTesting.PrivateObject](http://msdn.microsoft.com/en-us/library/microsoft.visualstudio.testtools.unittesting.privateobject.aspx) Class. 

Your not here to read the MSDN docs, so I'll read it to you:
Constructors:
  PrivateObject(Object) : Initializes a new instance of the PrivateObject class that creates the wrapper for the specified object.

Sooooooo simple. **Just don't forget**
```csharp
[assembly: InternalsVisibleTo("[ProjectThatNeedsAccessToInternals]")]
```

That line **must** exist in the AssemblyInfo.cs file of the project where the private object lives.

Let's take a look at the test for our private method.
```csharp

        [TestMethod]
        public void PrivateGetBadIdeaWithParamTest()
        {
            using (ShimsContext.Create())
            {
                SetupBadIdeaHttpShims();

                var privateBadIdea = new PrivateObject(new BadIdea());

                dynamic privateResult = privateBadIdea.Invoke("GetBadIdea", true);

                Assert.AreEqual(privateResult.badidea, "It's like soylent for foodies");
            }
        }
```

Again, the syntax is really easy to use. One potential gotcha is that the private method is accessed via a magic string.

Well, that's about it. With the techniques shown here, 100% test coverage is well within your reach. And when you get there, say hello.

[Previous Page](Testing-Your-Privates)