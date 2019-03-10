Define a custom logger by creating a subclass of `TheiaLogger` and set in `TheiaConfig.logger`

When defining your Logger, remember to use `logEnabled` for handle different outputs, since we want to give a minimal feedback for critical errors, even if log is disabled.

I.e.

```kotlin
override fun error( ex: TheiaException ) {
    if ( logEnabled ) ex.printStackTrace()
    else Log.d( THEIA_NAME, ex.actualMessage )
}
```