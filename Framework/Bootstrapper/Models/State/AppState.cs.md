# Application State

## [Bootstrapper\Models\State\AppState.cs](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Framework/Bootstrapper/Models/State/AppState.cs)

This class provides thread safe access to the BA's shared state. While the properties are safe to access and update from any thread, this class doesn't provide atomicity. The solution you're walking through doesn't need to perform atomic operations against the state. However, if you have the need to do so in your bundle, I suggest locking the [model](../Model.cs.md)'s `State` property when accessing its members like this.

```C#
lock (model.State)
{
    // perform atomic operations
}
```

If you do this, you'd also want to remove the code from the `AppState` properties because thread safety would no longer be needed.

### Bundle property

```C#
Bundle = new BootstrapperApplicationData().Bundle;
```

The `BootstrapperApplicationData` class reads BootstrapperApplicationData.xml and populates its Bundle property from data found in the file. We're exposing this data in the model's `Bundle` property. This property contains information about the packages in the bundle. During the install, you're often supplied with a package ID. You can use the Bundle property to look up info about the package.

← [Previous: __UI Facade__](../WpfFacade.cs.md) || [Next: __Phases Overview__](../../Phases/Phases%20Overview.md) →
