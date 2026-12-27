<!-- #region client|jo.emit.updateBps -->
The default bitrate is 20.000 bit/s
<!-- #endregion client|jo.emit.updateBps -->


<!-- #region server|jo.emit.registerDispatch -->
::: warning Since v2.19.0
Undeclared events are refused. To give outdated scripts time to be updated, you can relay them with `set jo_libs:emit:allowUndeclared on` in your `server.cfg`. It's unsafe: any client can then trigger these events on any player.

The `jo_libs:*` events are always refused.
:::
<!-- #endregion server|jo.emit.registerDispatch -->
