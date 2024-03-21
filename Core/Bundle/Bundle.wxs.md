# Bundle Source

## [Bundle\Bundle.wxs](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Core/Bundle/Bundle.wxs)

At the very top, you'll find a namespace reference for the WiX bootstrapper application layer.

```XML
xmlns:bal="http://wixtoolset.org/schemas/v4/wxs/bal"
```

That's followed by definitions for a few variables that will be referenced in the rest of the source.

The `Bundle` declares the structure of the bundle that will be built. In it, the `BootstrapperApplication` is defined. We reference `WixDotNetCoreBootstrapperApplicationHost`, which tells the WiX bundle that our BA is targeting .NET Core.

```XML
<BootstrapperApplication bal:CommandLineVariables="caseInsensitive">

    <bal:WixDotNetCoreBootstrapperApplicationHost SelfContainedDeployment="yes" />
      
    ...
      
</BootstrapperApplication>
```

After this, we add the BA's files to the bundle's payload. In [Bundle.wixproj](Bundle.wixproj.md), we used Heat to harvest the Bootstrapper assembly and all its dependencies. We'll use a `PayloadGroupRef` to reference the `PayloadGroup` that Heat produced.

```XML
<PayloadGroupRef Id="BA.publish" />
```

There's a definition for the format of the file name for log files emitted when the bundle is run. I've placed the bundle's version in the file name to make it easier to tell which bundle generated which log during an update.

```XML
<Log Prefix =".\$(var.ProductName)_$(var.ProductVersion)" Extension="log" />
```

I'm going to gloss over the `Chain` because there's a lot of WiX 3 help and tutorials that cover declaring a chain of packages. There's tons of functionality available to you; too much to be covered here. I will add that with v4, you need to include the `PrereqPackage` attribute to make sure the packages you deploy are included in the plan.

← [Previous: __.NET Core Solution Overview__](../Core%20Solution%20Overview.md) || [Next: __Bootstrapper Overview__](../Bootstrapper/Bootstrapper%20Overview.md) →
