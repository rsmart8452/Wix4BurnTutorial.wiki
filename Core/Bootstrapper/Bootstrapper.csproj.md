# Bootstrapper Project

## [Bootstrapper\Bootstrapper.csproj](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Core/Bootstrapper/Bootstrapper.csproj)

Note in the first line of this file that it's an SDK project using __*Microsoft.NET.Sdk*__. Looking at the first `PropertyGroup`, you'll find these properties specifying which .NET version we're targeting and the platform supported. The platform must match the one specified in `Bundle.wixproj`.

```XML
<TargetFramework>net8.0-windows</TargetFramework>
<Platforms>x64</Platforms>
```

The next properties pull in additional assembly references for both Win Forms and WPF. When building a WPF-based UI, you'll need both because a window handle will be needed. WPF doesn't provide this, but by pulling in Win Forms, you can get a handle for a WPF Window.

```XML
<UseWPF>true</UseWPF>
<UseWindowsForms>true</UseWindowsForms>
```

There's a large `ItemGroup` referencing the source from the .NET Framework solution. The source for our .NET Core BA is identical to the Framework's BA, so this project just references the source files instead of duplicating them.

You'll also find a reference to a single NuGet package. This provides all the WiX tools we'll be using.

```XML
<ItemGroup>
    <PackageReference Include="WixToolset.Mba.Core" Version="4.*" />
</ItemGroup>
```

← [Back: __.NET Core Solution Overview__](../Core%20Solution%20Overview.md)
