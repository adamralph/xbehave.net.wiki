Since xBehave.net is an extension to [xUnit.net](http://xunit.net), xBehave.net scenarios can be run using any tooling which is capable of running xUnit.net tests.

This includes, but is not restricted to:

* [xUnit.net](https://xunit.github.io/) runners
 * [Console](https://www.nuget.org/packages/xunit.runner.console)
 * [Visual Studio](https://www.nuget.org/packages/xunit.runner.visualstudio)
 * [MSBuild](https://www.nuget.org/packages/xunit.runner.msbuild)
* [TestDriven.Net](http://testdriven.net/)
* [ReSharper](http://www.jetbrains.com/resharper/)
* [NCrunch](http://www.ncrunch.net/)

When an xBehave.net scenario is executed, an xUnit.net test is generated for each step in the scenario. The scenario only succeeds if every step succeeds.

As soon as one step fails, all remaining steps in the scenario are not executed and are reported as skipped.

### Output
If the example shown in [[Quickstart]] is executed using xunit.console.exe, the html output is as follows:-

![xUnit.net console output](https://raw.githubusercontent.com/xbehave/xbehave.github.io/88023476477e02248d3389a976e18a0c8bfc7f6f/img/xbehave.xunit.console.html.png)

Depending on how your test runner works, you may have an equivalent output in a GUI or in the VS console.

The name of each test command consists of the containing type name, scenario name, a number used for ordering the output (see below) and the step description.

### Failure
If a step fails, you will see a message identifying that step and all subsequent steps will be skipped. E.g.

![xUnit.net console output failure](https://raw.githubusercontent.com/xbehave/xbehave.github.io/88023476477e02248d3389a976e18a0c8bfc7f6f/img/xbehave.xunit.console.html.fail.png)

### Ordering number

The ordering number is used to order steps in the test output. It starts at 1 and is incremented for each step in a scenario. It is shown with a single leading zero so that up to 99 steps are ordered correctly within a scenario.