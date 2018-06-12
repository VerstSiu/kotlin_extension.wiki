## API List

```kotlin
package com.ijoic.ktx.test

/*
 * junit framework assert
 */
fun<T> T?.assertExist(checkAction: (T.() -> Unit)? = null)
fun<T> T?.assertNotExist()

fun<T> assertProperty(property: KProperty0<T>, value: T)
```

## Usage

```kotlin
val user = User()
user.name = "Tony"
user.age = 11

user.assertExist {
  assertProperty(this::name, "Tony")
  assertProperty(this::age, 11)
}
```