## API List

Application toast will use application context to build toast always.

```kotlin
package com.ijoic.ktx.widget

/*
 * Page toast.
 */
fun Context?.showToast(message: String?[, duration: Int])
fun Context?.showToast(messageRes: Int[, duration: Int])

/*
 * Application toast.
 */
fun Context?.showAppToast(message: String?[, duration: Int])
fun Context?.showAppToast(messageRes: Int[, duration: Int])
```

## Usage

page toast:

```kotlin
val context = getContext()

context.showToast("Hello World!")
context.showToast(R.string.tip_welcome, Toast.LENGTH_LONG)
```

application toast:

```kotlin
val context = getContext()

context.showAppToast("Hello World!")
context.showAppToast(R.string.tip_welcome, Toast.LENGTH_LONG)
```