Adding fakes is actually surprisingly simple.

* In your unit test project, first add the reference you want to fake.
* Right-click on the reference, and select "Add Fakes Assembly."
    * On my machine this usually goes quickly, but has taken up to 10 seconds in the past.
* Your done!

Now that we have the fakes added, we can use them in our tests.

One thing that is different w/ fakes is the syntax. All tests relying on the fakes **must** be inside a using statement. 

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
Above we see the word "shim" being used. There are 3 major parts to the fakes pattern. The fakes assembly itself, which is an xml file in the directory called fakes. This file contains the definitions of all your fake-able classes. These classes can be fakes in two ways, shims and stubs.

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