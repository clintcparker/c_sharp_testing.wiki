##The application
The basic application. One public class, containing one public method and one private method. This code is dependent on an external website.

We'll see how we can easily mock that dependency in our tests.

The app:

```csharp
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Web.Helpers;

namespace FakesTesting
{
    public class BadIdea
    {
        /// <summary>
        /// public wrapper, returns part of the object
        /// </summary>
        /// <returns></returns>
        public string GetNewBadIdea()
        {
            try
            {
                var json = GetBadIdea();
                return json.badidea;
            }
            catch (Exception)
            {
                return "Uh Oh. We just had an accident.";
            }
        }


        /// <summary>
        /// private method to handle network
        /// </summary>
        /// <returns></returns>
        private dynamic GetBadIdea(bool weirdBool = false)
        {
            if (!weirdBool){
                var httpClient = new HttpClient();
                httpClient.DefaultRequestHeaders.Accept.Clear();
                httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

                var response = httpClient.GetAsync("http://badideas.herokuapp.com/").Result;
                response.EnsureSuccessStatusCode(); 
                var responseContent = response.Content;
                var responseBody = responseContent.ReadAsStringAsync().Result;
                var json = Json.Decode(responseBody);
                return json;
            }
            dynamic d = new
                {
                    badidea = "It's like soylent for foodies"
                };
            return d;
        }
    }
}
```
	
As you can see this application has dependencies on http://badideas.herokuapp.com, a poorly engineered site that goes down often.

We'll need to somehow remove the external dependency, so our tests can run in any environment. We'll do this by adding a [Microsoft Fakes] (http://msdn.microsoft.com/en-us/library/hh549175.aspx) reference.

Let's take look at [Adding Fakes](Adding-Fakes)

[Previous Page](Coverage-Tutorial) -- [Next Page](Adding-Fakes)