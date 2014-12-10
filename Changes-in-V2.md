### New
* Based on xUnit 2.0 (currently pre-release) and supporting all new xUnit.net 2.0 features.
* Support for all platforms supported by xUnit.net 2.0 (Desktop .NET 4.5+, Windows 8.1+ (Universal), Windows Phone 8 (Silverlight), Windows Phone 8.1+ (Universal), MonoTouch, MonoAndroid, Xamarin.iOS, Portable Libraries (supporting Profile259), ASP.NET vNext.) *(Work in progress - the current pre-release package only supports Desktop .NET 4.5+.)*

### Changed
* [[Object disposal]] and [[Teardown]] is no longer performed in a separate test. Failure will be communicated in the same way that xUnit.net 2.0 communicates failure to run the `After()` method of a `BeforeAfterTestAttribute`, i.e. a failed test will be shown in the case, in addition to the usual tests which are generated from the scenario.

### Removed
* `Given()`, `When()`, `Then()`, `And()` and `But()`. Use `f()` or `_()` instead.
* [[Timeouts]] have been removed under the same rationale used for [xUnit.net](http://xunit.github.io/docs/test-migration.html).
* [[Isolated steps]] have been removed as this is a rarely (if ever) used feature that adds considerable implementation overhead.
* [[Object disposal]] without passing a context object to `Using()` (already deprecated in 1.0).
* An undocumented feature which allows global continuation of step execution when certain types of step fail.
* An undocumented feature which allows omission of arguments from scenario names in test output.
