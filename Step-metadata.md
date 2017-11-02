The context object that is passed into a step delegate gives you access to metadata about the current step and scenario.

For example, you may want to interact with the file system isolate all your actions in a dedicated sub-folder for the scenario:

```C#
[Scenario]
public void SomeScenario(string folderName)
{
    "Given a folder"
        .x(c => Directory.CreateDirectory(folderName = c.Step.Scenario.DisplayName))
        .Teardown(() => Directory.Delete(folderName));

    "When..."
        .x(() => ...);

    "Then..."
        .x(() => ...);
}
```