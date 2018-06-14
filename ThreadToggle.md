## API List

```kotlin
com.ijoic.ktx.util

/*
 * Main thread
 */
fun Looper.main(action: () -> Unit)
val Looper.handler: Handler
```

## Usage

execute actions at main thread:

```kotlin
// called from any thread
Looper.main { showToast("Hello world!") }
```

use handler to make thread toggle:

```kotlin
// called from any thread
Looper.handler.postDelayed({
  showToast("message delayed")
}, 2000)
```