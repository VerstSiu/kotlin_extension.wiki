## API List

```kotlin
package com.ijoic.ktx.util

/*
 * Hex convert
 */
fun Int.toHex([upperCase: Boolean]): String
```

## Usage

```kotlin
val color = 0xffffcc00.toInt()

println(color.toHex(upperCase = false)) // ffffcc00
println(color.toHex(upperCase = true)) // FFFFCC00
```