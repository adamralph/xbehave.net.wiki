Instead of this:

![image](https://user-images.githubusercontent.com/677704/31703944-426350a6-b3df-11e7-9d0a-5d9993171849.png)

you see this

![image](https://user-images.githubusercontent.com/677704/31703926-312481ca-b3df-11e7-9dda-52740faff31d.png)

This is a [known bug in older versions of ReSharper](https://youtrack.jetbrains.com/issue/RSRP-464565). The bug was fixed in [ReSharper 2017.3](https://github.com/xbehave/xbehave.net/issues/373#issuecomment-339154398).

You will only encounter this ReSharper bug if your test project is using the new "SDK style" C# or VB projects which were introduced in Visual Studio 2017/MSBuild 15. If you are using the old-style projects then you are not affected.
