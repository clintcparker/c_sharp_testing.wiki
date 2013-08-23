Adding fakes is actually surprisingly simple.

* In your unit test project, first add the reference you want ro fake.
* Right-click on the reference, and select add fakes assembly.
    * On my machine this usually goes quickly, but has taken up to 10 seconds in the past.
* Your done!

Now that we have the fakes added, we can use them in our tests.

One thing that is different w/ fakes is the syntax. All tests relyins on the fakes must be inside a using statement. 

**Example:**
```csharp
[TestMethod]
public void ExampleTest()
    using (ShimsContext.Create()){
        //Test code and fake behaviors go here
        //I put my assertions her too
    }
}
```

