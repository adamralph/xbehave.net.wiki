xBehave.net scenarios can be run using any tooling which is capable of running xUnit.net tests. This includes, but is not restricted to:

* xunit.console.exe/xunit.console.clr4.exe
* TestDriven.Net
* Resharper
* Visual Studio test runner in VS2012 or later

When an xBehave.net scenario is executed, am xUnit.net test command is generated for each step in the scenario. In order for the scenario to succeed, every step in the scenario must succeed.

As soon as a step in a scenario fails, all remaining steps in the scenario are not executed and are marked as failures. This behaviour can be overridden, see [[Continuing step execution after failure]].

If the example shown in [[Quickstart]] is executed using xunit.console.clr4.exe, the output is as follows:-

```xml
<assembly name="C:\Users\JohnDoe\Documents\Visual Studio 2012\Projects\ClassLibrary1\ClassLibrary1\bin\Debug\ClassLibrary1.dll" run-date="2013-09-29" run-time="15:31:55" configFile="C:\Users\JohnDoe\Documents\Visual Studio 2012\Projects\ClassLibrary1\packages\xunit.runners.1.9.2\tools\xunit.console.clr4.exe.Config" time="0.357" total="5" passed="5" failed="0" skipped="0" environment="64-bit .NET 4.0.30319.33440" test-framework="xUnit.net 1.9.2.1705">
    <class time="0.357" name="XBehaveQuickStart.CalculatorFeature" total="5" passed="5" failed="0" skipped="0">
        <test name="XBehaveQuickStart.CalculatorFeature.Addition() [01.01.01] Given the number 1" type="XBehaveQuickStart.CalculatorFeature" method="Addition" result="Pass" time="0.353" />
        <test name="XBehaveQuickStart.CalculatorFeature.Addition() [01.01.02] And the number 2" type="XBehaveQuickStart.CalculatorFeature" method="Addition" result="Pass" time="0.000" />
        <test name="XBehaveQuickStart.CalculatorFeature.Addition() [01.01.03] And a calculator" type="XBehaveQuickStart.CalculatorFeature" method="Addition" result="Pass" time="0.000" />
        <test name="XBehaveQuickStart.CalculatorFeature.Addition() [01.01.04] When I add the numbers together" type="XBehaveQuickStart.CalculatorFeature" method="Addition" result="Pass" time="0.000" />
        <test name="XBehaveQuickStart.CalculatorFeature.Addition() [01.01.05] Then the answer is 3" type="XBehaveQuickStart.CalculatorFeature" method="Addition" result="Pass" time="0.004" />
    </class>
</assembly>
```