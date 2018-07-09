## API List

```kotlin
package com.ijoic.ktx.util

class ValueBox<T> {
  var value: T
}

fun<T> boxOf(defValue: T): ValueBox<T>
fun<T> optionalBoxOf(defValue: T? = null): ValueBox<T?>
```

## Usage

```kotlin
val boolBox = boxOf(false)

boolBox.value = true
println("bool value: ${boolBx.value}") // bool value: true

val stringBox = optionBoxOf<String>()

stringBox.value = "Tony"
println("string value: ${strinbBox.value}") // string value: Tony
```