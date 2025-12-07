For those that are running Visual Studio on high DPI systems using a setting of 125% (120) DPI or more, opening this project will cause the WinFroms designer to scale different size and location information for the application's UI on subsequent saves. This will break the DPI support for lower DPI systems and cause elements of the application to display incorrectly. Microsoft has been aware of the issue for awhile, and have finally fixed it in a somewhat native way.

## Setting Windows Form Designer to DPI Unaware
Add the below config to the `*.prj` file. This will allow Visual Studio to run in high DPI mode while the designer runs in DPI unaware mode:

```xml
<PropertyGroup>
  ...
  <ForceDesignerDPIUnaware>true</ForceDesignerDPIUnaware>
</PropertyGroup>
```

**NOTE:** Once this project is upgraded to .NET 10, this setting will already be included as part of the repo files.

This is a much better option that having to the whole IDE running in DPI unaware mode, which makes all the text and other UI elements blurry.

**Reference:** https://learn.microsoft.com/en-us/visualstudio/designers/disable-dpi-awareness