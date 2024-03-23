# Declaring the Bootstrapper Assembly

__WixToolset.Mba.Host.config__ [(.NET Framework)](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Framework/Bootstrapper/WixToolset.Mba.Host.config) || [(.NET Core)](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Core/Bootstrapper/WixToolset.Mba.Host.config)

A config file is needed to help the bundle find and start up the BA. This file must be named `WixToolset.Mba.Host.config`. In it, a `BootstrapperSectionGroup` is declared (here named *wix.bootstrapper*). This section notes which assembly contains the BA.

```XML
<wix.bootstrapper>
    <host assemblyName="Bootstrapper"/>
</wix.bootstrapper>
```

# startup Element

## .NET Framework

The `startup` element is required for .NET Framework and tells the bundle which framework version the BA is targeting.

```XML
<startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6.2"/>
</startup>
```

## .NET Core

.NET Core does not use the `startup` element and it will be ignored if it is included.

← [Previous: __Bootstrapper Overview__](https://github.com/rsmart8452/Wix4BurnTutorial/wiki/Bootstrapper-Overview) || [Next: __WpfBaFactory Class__](https://github.com/rsmart8452/Wix4BurnTutorial/wiki/WpfBaFactory-Class) →
