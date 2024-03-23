# [Bootstrapper.Phases.CancelHandler](https://github.com/rsmart8452/Wix4BurnTutorial/blob/main/Framework/Bootstrapper/Phases/CancelHandler.cs)

Cancellation is handled by setting the event argument's `Cancel` property to 'true' in WiX events that support this property. If this is done, Windows Installer will roll back the install as needed and return an HRESULT of ERROR_INSTALL_USEREXIT or WiX will raise the `Error` event with an error code that indicates the install was cancelled.

So, let's cover how to set that `Cancel` property to `true`, as well as an edge case you can support.

It's easy to cache a cancel request. In the sample code, this is done by setting the `AppState.CancelRequested` property to `true`. This is all the UI does when the user hits the Cancel button.

## CheckForCancel method

Many of the WiX event arguments are derived from the `CancellableHResultEventArgs` class. Consequently, we subscribe every event whose event argument is derived from this to the `CancelHandler.CheckForCancel` method. This is done in `WpfBaFactory.SubscribeCancelEvents`. As WiX raises these events, we can check to see if a request to cancel has been cached and set the `Cancel` property.

```C#
if (!e.Cancel && _state.CancelRequested)
    e.Cancel = true;
```

That should cover cancellation, but there are a couple of edge cases that I'll mention for the sake of completion.

## CheckResult method

- `ExecuteFilesInUse` - If you don't handle this event, the install will require a reboot to complete. While it's a scenario you must expect, it shouldn't be a common situation for most installers.
- `ExecuteMsiMessage` - This event is raised when a package needs to send a message to the user, possibly in a message box that the user must respond to. Ignoring all the problems with this scenario, I'll just say I hope you're not in this position and I'd guess that most of you aren't.

If you're supporting either of these events, you can send a request to cancel using the event arguments. But these event arguments are derived from `ResultEventArgs` not `CancellableHResultEventArgs`. So, the handling will be a little different.

You set the `Result` property to `Cancel` if it's not already set to another failure value.

```C#
if (e.Result != Result.Abort &&
    e.Result != Result.Error &&
    e.Result != Result.Cancel &&
    _model.State.CancelRequested)
{
    e.Result = Result.Cancel;
}
```

← [Previous: __ApplyPhase Class__](https://github.com/rsmart8452/Wix4BurnTutorial/wiki/ApplyPhase-Class) || [Next: __ProgressHandler Class__](https://github.com/rsmart8452/Wix4BurnTutorial/wiki/ProgressHandler-Class) →
