## API List

```kotlin
package com.ijoic.ktx.util

/*
 * Map lazy
 */
fun<R, T> mapLazy(initializer: () -> T) = object: ReadOnlyProperty<R, T>
```

## Usage

```kotlin
fun<R> bindQueryKey(suffix: String) = mapLazy<R, String> { "query_$suffix" }
```

## See also

* [lazy create](LazyCreate)