# Properties
## `image`:
  The `AsyncImageSource` for the image to load into `target`

  Default is *null*.

  This param in **"partially" required**, if no value is passed, `Theia` will try to use `palceholder`, if also `placeholder` is null, an `ImageSourceNotSetException` will be thrown

  Extensions:

  * `imageBitmap`
  * `imageDrawable`
  * `imageDrawableRes`
  * `imageFile`
  * `asyncImageFile`
  * `imageUrl`


## `target`: 
The `ImageView` where to load the `image`

  Default is `null`

  On `PerTargetedTheia` this value is already set, since the instance can only be retrieved from an `ImageView` and can't be changed

## `placeholder`: 
The image to load as placeholder for async requests.

  Default is `TheiaConfig.defaultPlaceholder` ( `null` )

  It will be ignored for *successful* `Sync` requests, but it will be used anyway if:

  * there is an error loading `image` and no `error` is supplied
  * `error` is `Async`

  Extensions:

  - `placeholderBitmap`
  - `placeholderDrawable`
  - `placeholderDrawableRes`
  - `placeholderFile`

## `error`: 
The image to load if some error occurred while loading `image`

  Default is `TheiaConfig.defaultError` ( `null` )

  Extensions:

  - `errorBitmap`
  - `errorDrawable`
  - `errorDrawableRes`
  - `errorFile`
  - `asyncErroreFile`
  - `errorUrl`

## `dimensions`:
Override dimensions of images to load, this param is required if `target` is not set

Default is _null_

## `scaleError`: 
If _true_  `error` will respect `scaleType`, else use `TheiaConfig.defaultScaleError` ( `TheiaParams.ScaleType.Center` )

  Default is `TheiaConfig.defaultScaleError` ( `false` )

## `scalePlaceholder`: 
If _true_  `placeholder` will respect `scaleType`, else use `TheiaConfig.defaultScalePlaceholder` ( `TheiaParams.ScaleType.Center` )

  Default is `TheiaConfig.defaultScalePlaceholder` ( `false` )

## `scaleType`:
The `TheiaParams.ScaleType` to apply to `image`

  Default is: `TheiaParams.defaultScaleType` ( `TheiaParams.ScaleType.Center` )

  Supported types:

  * `Center`: The image will be resized to be centered in the `ImageView`
    Proportions will be preserved, the image will be fully visible and so one dimension will be smaller than `ImageView`

  * `Crop`: The image will cropped to the size of the `ImageView`

    No resizing will be applied

  * `Fit`: The image will be resized to fit the `ImageView`

    Proportions will be preserved, the image will be partially visible on its width or height as long as the `ImageView` has not the same proportions as the image.

  * `Stretch`: The image will be stretched to fill the `ImageView`

    Proportions won't be preserved and the image will be distorted

## `shape`: 
The `TheiaParams.Shape` to apply to `image`

  Default is `TheiaConfig.defaultShape` ( `TheiaParams.Shape.Square` )

  Supported shapes:

  * `Round`
  * `Square`

## `useCache`: 
If *true* cache will be used for this request. 

  Default is `TheiaConfig.defaultUseCache` ( `true` )

## private `completionCallback`:
A `CompletionCallback` that will be called when `image` is ready

Default is _null_

Set it via `onCompletion` function

## private `errorCallback`:
An `ErrorCallback` that will be called when something went wrong loading `image`

Default is _null_

Set it via `onError` function

## private `extraTransformations`: 
Add a new `TheiaTransformation` to `extraTransformations` within `plus` operator.

# Functions
## `onCompletion( CompletionCallback )`:
Set a `CompletionCallback` that will be called when `image` is ready

## `onError( ErrorCallback )`:
Set an `ErrorCallback` that will be called when something went wrong loading `image`

## operator `plus( TheiaTransformation )`:
Add a new `TheiaTransformation` to `extraTransformations` within plus operator
E.g.

```kotlin
theia {
    + SomeCustomTransformation
    + AnotherTransformation
}
```