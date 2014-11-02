Assertions can be written using xUnit.net assertions or the library of your choice (our recommendation is [FluentAssertions](https://github.com/dennisdoomen/FluentAssertions), which has some better [documentation](https://github.com/dennisdoomen/fluentassertions/wiki)).

### Examples
#### Using xUnit.net assertion
```csharp
// Simple assertion
[Scenario]
public void CreatingAnHttpWebRequest(string url, HttpWebRequest request, Exception ex)
{
    "Given a valid HTTP URL"
        .f(() => url = "http://www.example.com");

    "When I create an HTTP web request"
        .f(() => request = (HttpWebRequest) WebRequest.Create(url));

    "Then the user agent is null"
        .f(() => Assert.Null(request.UserAgent));
}

// Expected exception assertion
[Scenario]
public void CreatingAWebRequestWithAnEmptyUrl(string url, Exception ex)
{
    "Given an empty URL string"
        .Given(() => url = String.Empty);

    "When create a web request"
        .When(() => ex = Record.Exception(() => WebRequest.Create(url)));

    "Then a UriFormatException is thrown"
        .Then(() => Assert.IsType<UriFormatException>(ex));
}
```
#### Using FluentAssertions assertion
```csharp

using FluentAssertions;

// Simple assertion
[Scenario]
public void CreatingAnHttpWebRequest(string url, HttpWebRequest request, Exception ex)
{
    "Given a valid HTTP URL"
        .f(() => url = "http://www.example.com");

    "When I create an HTTP web request"
        .f(() => request = (HttpWebRequest) WebRequest.Create(url));

    "Then the user agent is null"
        .f(() => request.UserAgent.Should().BeNull());
}

// Expected exception assertion
[Scenario]
public void CreatingAWebRequestWithAnEmptyUrlString(string url, Exception ex)
{
    "Given an empty URL string"
        .Given(() => url = String.Empty);

    "When I add a site"
        .When(() => ex = Record.Exception(() => WebRequest.Create(url)));

    "Then a UriFormatException is thrown"
        .Then(() => ex.Should().BeOfType<UriFormatException>());
}
```