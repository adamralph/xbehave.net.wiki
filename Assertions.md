Assertions can be written using XUnit or the library of your choice (our recommendation is [FluentAssertions](https://github.com/dennisdoomen/FluentAssertions), which has some better [documentation](https://github.com/dennisdoomen/fluentassertions/wiki)).

### Examples
```csharp
// Example of a simple XUnit assertion
[Scenario]
public void UserAgnetShouldBeNull(string url, HttpWebRequest request, Exception ex)
{
    "Given a valid URL"
        .Given(() => url = "http://www.example.com");

    "When I get a web request object"
        .When(() => request = (HttpWebRequest) WebRequest.Create(url));

    "Then the user agent is null"
        .Then(() => Assert.Null(request.UserAgent));
}

// Expected-exception example using plain XUnit assertions.
[Scenario]
public void WebRequestShouldThrowException(string url, Exception ex)
{
    "Given the URL is empty"
        .Given(() => url = String.Empty);

    "When I add a site"
        .When(() => ex = Record.Exception(() => WebRequest.Create(url)));

    "Then a UriFormatException is thrown"
        .Then(() => Assert.IsType<UriFormatException>(ex));
}

using FluentAssertions;
// Expected-exception example using the Fluent Assertions library
[Scenario]
public void WebRequestShouldThrowException_Fluent(string url, Exception ex)
{
    "Given the URL is empty"
        .Given(() => url = String.Empty);

    "When I add a site"
        .When(() => ex = Record.Exception(() => WebRequest.Create(url)));

    "Then a UriFormatException is thrown"
        .Then(() => ex.Should().BeOfType<UriFormatException>());
}

// Example using the Fluent Assertions library
public class CalculatorFeature
{
    [Scenario]
    public void Addition(int x, int y, Calculator calculator, int answer)
    {
        "Given the number 1"
            .Given(() => x = 1);

        "And the number 2"
            .And(() => y = 2);

        "And a calculator"
            .And(() => calculator = new Calculator());

        "When I add the numbers together"
            .When(() => answer = calculator.Add(x, y));

        "Then the answer is 3"
            .Then(() => answer.Should().Be(3));
    }
}
```