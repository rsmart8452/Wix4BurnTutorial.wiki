# Bootstrapper Project

## [Bootstrapper\Bootstrapper.csproj](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Framework/Bootstrapper/Bootstrapper.csproj)

Note in the first line of this file that it's an SDK project using __*Microsoft.NET.Sdk*__. Looking at the first `PropertyGroup`, you'll find these properties which specify the platform supported and the architecture targeted during build. This matches the architecture specified in `Bundle.wixproj`. Since this is targeting .NET Framework, choose the lowest framework version you have access to in order to avoid deployment issues when end users run your bundle.

```XML
<TargetFramework>net462</TargetFramework>
<Platforms>x64</Platforms>
<RuntimeIdentifier>win-x64</RuntimeIdentifier>
```

The next properties pull in additional assembly references for both Win Forms and WPF. When building a WPF-based UI, you'll need both because a window handle will be needed. WPF doesn't provide this, but by pulling in Win Forms, you can get a handle for a WPF Window.

```XML
<UseWPF>true</UseWPF>
<UseWindowsForms>true</UseWindowsForms>
```

You'll also find a reference to a single NuGet package. This provides all the WiX tools we'll be using.

```XML
<ItemGroup>
    <PackageReference Include="WixToolset.Mba.Core" Version="4.*" />
</ItemGroup>
```

← [Back: __.NET Framework Solution Overview__](../Framework%20Solution%20Overview.md)
