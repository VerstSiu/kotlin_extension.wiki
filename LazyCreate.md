## API List

```kotlin
package com.ijoic.ktx.util

/*
 * value/variable
 */
fun<T> T?.orCreate(creator: () -> T): T
fun<T> T?.orCreate(creator: () -> T, onCreate: (T) -> Unit): T

/*
 * public/internal/private property
 */
fun<T> KMutableProperty0<T?>.getOrCreate(creator: () -> T): T
fun<T> KMutableProperty0<T?>.replace(creator: () -> T): T
fun<T> KMutableProperty0<T>.replaceExist(creator: () -> T): T

/*
 * map
 */
fun<KEY, VALUE> MutableMap<KEY, VALUE>.getOrCreate(key: KEY, creator: () -> VALUE): VALUE
```

## Usage

normal value/variable:

```kotlin
val name: String? = null
println(name.orCreate { "Tony" }) // "Tony"
```

public/internal/private property:

```kotlin
class MyClass {
  private var name: String? = null

  fun printName() {
    val name = this::name.getOrCreate { "Tony" }
    println("${this.name}, $name") // "Tony", "Tony"

    this.name = null
    println("${this.name}, $name") // null, "Tony"
  }
}
```

mutable map:

```kotlin
val map = HashMap<String, String>()
val name = map.getOrCreate("name") { "Tony" }

println("${map["name"]}, $name") // "Tony", "Tony"
```