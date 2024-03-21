# WiX Config File

## [Bootstrapper\WixToolset.Mba.Host.config](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Framework/Bootstrapper/WixToolset.Mba.Host.config)

A config file is needed to help the bundle find and start up the BA. This file must be named `WixToolset.Mba.Host.config`. In it, a `BootstrapperSectionGroup` is declared (here named *wix.bootstrapper*). This section notes which assembly contains the BA.

```XML
<wix.bootstrapper>
    <host assemblyName="Bootstrapper"/>
</wix.bootstrapper>
```

The `startup` element tells the bundle which .NET Framework version the BA is targeting.

```XML
<startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6.2"/>
</startup>
```

← [Previous: __Bootstrapper Overview__](Bootstrapper%20Overview.md) || [Next: __Bootstrapper App Factory__](WpfBaFactory.cs.md) →
