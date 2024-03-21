# WiX Config File

## [Bootstrapper\WixToolset.Mba.Host.config](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Core/Bootstrapper/WixToolset.Mba.Host.config)

A config file is needed to help the bundle find and start up the BA. This file must be named `WixToolset.Mba.Host.config`. In it, a `BootstrapperSectionGroup` is declared (here named *wix.bootstrapper*). This section notes which assembly contains the BA.

```XML
<wix.bootstrapper>
    <host assemblyName="Bootstrapper"/>
</wix.bootstrapper>
```

> [!TIP]
> As of this writing, there is much WiX help and samples showing how to author a `startup` element for the config file. This can cause confusion because .NET Core versions are not among the supported run times. The `startup` element is ignored when the BA targets .NET Core and may be safely omitted.

← [Previous: __Bootstrapper Overview__](Bootstrapper%20Overview.md) || [Next: __Bootstrapper App Factory__](../../Framework/Bootstrapper/WpfBaFactory.cs.md) →
