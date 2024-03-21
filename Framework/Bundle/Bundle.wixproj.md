# Bundle Project

## [Bundle\Bundle.wixproj](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Framework/Bundle/Bundle.wixproj)

In the first `PropertyGroup`, you'll find

```XML
<Platforms>x64</Platforms>
<InstallerPlatform>x64</InstallerPlatform>
```

You select which architectures your project will support in `Platforms` with a semi-colon delimited list. Here, only one architecture is specified. In `InstallerPlatform`, you select which of the `Platforms` to build. There's only one, so that's specified.

You'll find a `ProjectReference` to the Bootstrapper project. This isn't necessary, but sets up some WiX variables that can help when working in the bundle's source code.

There's a `PackageReference` to the *WixToolset.Bal.wixext* NuGet package.

I personally like to suppress debug files when doing a release build. WiX has its own `SuppressPdbOutput` property. If that interests you, you can add a property group which applies when the `Condition` matches a release build.

```XML
<PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|x64' ">
    <SuppressPdbOutput>True</SuppressPdbOutput>
</PropertyGroup>
```

← [Back: __.NET Framework Solution Overview__](../Framework%20Solution%20Overview.md)
