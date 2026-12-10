# Getting Started with the Syncfusion .NET MAUI Ribbon

This sample demonstrates how to configure and display the Syncfusion .NET MAUI Ribbon (`SfRibbon`) control in a .NET MAUI application.

## Prerequisites

- .NET 11 SDK with the .NET MAUI workload installed.
- NuGet packages:
  - `Syncfusion.Maui.Core`
  - `Syncfusion.Maui.Ribbon`

## Register the Syncfusion Handler

In `MauiProgram.cs`, import `Syncfusion.Maui.Core.Hosting` and call `ConfigureSyncfusionCore()` on the `MauiAppBuilder`:

```csharp
using Syncfusion.Maui.Core.Hosting;

public static class MauiProgram
{
    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();
        builder
            .UseMauiApp<App>()
            .ConfigureSyncfusionCore()
            .ConfigureFonts(fonts =>
            {
                fonts.AddFont("OpenSans-Regular.ttf", "OpenSansRegular");
                fonts.AddFont("OpenSans-Semibold.ttf", "OpenSansSemibold");
            });

        return builder.Build();
    }
}
```

## Import the Namespace and Add the Control

In `MainPage.xaml`, add the `Syncfusion.Maui.Ribbon` XML namespace and define `SfRibbon` with tabs, groups, and buttons:

```xml
<ContentPage x:Class="GettingStartedRibbon.MainPage"
             xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:ribbon="clr-namespace:Syncfusion.Maui.Ribbon;assembly=Syncfusion.Maui.Ribbon">

    <Grid RowDefinitions="Auto,*">
        <ribbon:SfRibbon x:Name="ribbon">
            <ribbon:SfRibbon.Tabs>
                <ribbon:SfRibbonTab Header="Home">
                    <ribbon:SfRibbonGroup Header="Clipboard">
                        <ribbon:SfRibbonButton Text="Paste" />
                        <ribbon:SfRibbonButton Text="Cut" />
                        <ribbon:SfRibbonButton Text="Copy" />
                    </ribbon:SfRibbonGroup>
                </ribbon:SfRibbonTab>
                <ribbon:SfRibbonTab Header="Insert">
                    <ribbon:SfRibbonGroup Header="Illustrations">
                        <ribbon:SfRibbonButton Text="Picture" />
                        <ribbon:SfRibbonButton Text="Shape" />
                    </ribbon:SfRibbonGroup>
                </ribbon:SfRibbonTab>
            </ribbon:SfRibbon.Tabs>
        </ribbon:SfRibbon>
    </Grid>

</ContentPage>
```

## Run the Sample

Open `GettingStartedRibbon/GettingStartedRibbon.slnx` or run:

```sh
dotnet build GettingStartedRibbon/GettingStartedRibbon.csproj -f net11.0-windows10.0.19041.0
```