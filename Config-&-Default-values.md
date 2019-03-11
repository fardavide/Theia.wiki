`Theia` can be configured via `TheiaConfig`, which also can be invoked with a lambda with itself as receiver:

Both `TheiaConfig.defaultShape = Round` and `TheiaConfig { defaultShape = Round }` are valid. The invocation syntax can be use for set multiple values

E.g.

```kotlin
TheiaConfig {
    defaultShape = Round
    defaultScaleError = true
}
```
# Params
## `cacheDuration`: 
A `Duration` representing how long the cached images should be used before use fresh data. 

  Default is 1 month ( `1.months` )

## `defaultCacheDirectory`: 
The default `File` directory where to store cache.
  Note: changing default directory may require `permission.READ_EXTERNAL_STORAGE` and `permission.WRITE_EXTERNAL_STORAGE`
  Default is `initDefaultCacheDir` ( `context.cacheDir` )

## `defaultError`: 
The default image to be load as error if no other value is set. 

  Default is _null_

## `defaultPlaceholder`: 
The default image to be used as placeholder if no other value is set. 

  Default is _null_


## `defaultScaleError`: 
If _true_ `error`s will respect the `TheiaParams.scaleType`, else use. `defaultScaleType `

  Default is *false*


## `defaultScalePlaceholder`: 
If _true_ `placeholder`s will respect the `TheiaParams.scaleType`, else use. `defaultScaleType `

  Default is *false*

## `defaultShape`: 
The default `TheiaParams.Shape` to use if none is specified explicitly. 

  Default is `TheiaParams.Shape.Square`

## `defaultUseCache`: 
If *true* use cache. 

  Default is *true*


## `httpClient`: 
The `HttpClient` for execute web calls

  Default is *HttpClient()*

## `loggingEnabled`: 
Whether the logging should be enabled. 

  Default is `BuildConfig.DEBUG`

## `logger`: 
A `TheiaLogger` for print messages. 

  Default is `DefaultTheiaLogger`
