Adding fakes is actually surprisingly simple.

* In your unit test project, first add the reference you want to fake.
* Right-click on the reference, and select "Add Fakes Assembly."
    * On my machine this usually goes quickly, but has taken up to 10 seconds in the past.
* You're done!

Now that we have the fakes added, we can use them in our tests.

One thing that is different w/ fakes is the syntax. All tests relying on the fakes **must** be inside a `using` statement. 

**Example:**
```csharp
[TestMethod]
public void ExampleTest() {
    using (ShimsContext.Create()){
        //Test code and fake behaviors go here
        //I put my assertions her too
    }
}
```


###Fakes, Shims, and Stubs
Above we see the word "shim" being used. There are 3 major parts to the fakes pattern. The fakes assembly itself, which is an xml file in the directory called fakes. This file contains the definitions of all your fake-able classes. These classes act as fakes in two ways: "shims," and "stubs".

Shims are used for defining the behaviors of classes which are not instantiated explicitly by the test. In our case, our code to be tested is using the itself instantiating an HttpClient, so we will use Shims.

Stubs are used to get a specific instance of an object, usually one with a protected constructor. They can also be used to set values on properties that have no setter.

In short, Shims are for faking methods and Stubs are for faking properties.

Here is the Shims setup for our tests:
```csharp
private static void SetupBadIdeaHttpShims(){
    ShimHttpClient.AllInstances.GetAsyncString = (client, s) =>
        {
            var httpResponseMessage = new HttpResponseMessage(HttpStatusCode.OK)
            {
                Content = new StringContent("{badidea:\"It's like tumblr for lamps\"}")
            };
            var task = Task.FromResult(httpResponseMessage);
            return task;
        };
}
```
I like to put Shim setups into reusable private methods.

In this setup, we using the awesome power of "AllInstances."
```csharp
ShimHttpClient.AllInstances.GetAsyncString = (client, s) => {}
```

Explanation of the above: 
Hijack **All** instances of the HttpClient class. This scope is code touched within the execution of the using statement. For all HttpClients, set the behavior of the method HttpClint.GetAsync(string url) as that of the anonymous function defined here.

This is a fantastic tool. In the past I would've had to make an interface plus an adapter, adding complication to the code I'm testing just to test it. With the code above, I haven't had to touch the code I'm actually testing.

Back to the actual setup. We're telling GetAsync to always return a successful HttpResponse object with predefined content. We do have access to the state of the client at the time pf request, as well as to the string parameter value, which is really nice for having conditional behaviors for the same shimmed method.

We're also using Task.FromResult(). This has been a life saver for testing async methods. It works exactly like the name implies.

With the shim setup shown, we can have confidence that our tests will perform consistently and are agnostic of their environment.

Even with all the awesomeness fakes has brought, we still won't have 100% test coverage. The private method takes an optional parameter, which alters the flow.

So lets all test our private methods. [Testing Your Privates](Testing-Your-Privates)

[Previous Page](Adding-Fakes) -- [Next Page](Testing-Your-Privates)