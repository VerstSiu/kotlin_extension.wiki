## API List

weak holder:

```kotlin
package com.ijoic.ktx.util.weak

interface WeakHolder<T> {
  fun get(): T?
  fun set(instance: T?)
}
```

extension:

```kotlin
package com.ijoic.ktx.util.weak

/*
 * Weak
 */
fun<R, T> weak(creator: () -> T): ReadOnlyProperty<R, T>
fun<R, T> weak(holder: WeakHolder<T>, creator: () -> T) = object: ReadOnlyProperty<R, T>

/*
 * Weak function(single parameter)
 */
fun<R, T, PARAM> weakFun(creator: (PARAM) -> T): ReadOnlyProperty<R, (PARAM) -> T>
fun<R, T, PARAM> weakFun(holder: WeakHolder<T>, creator: (PARAM) -> T) = object: ReadOnlyProperty<R, (PARAM) -> T>

/*
 * Weak function(double parameter)
 */
fun<R, T, P1, P2> weakFun(creator: (P1, P2) -> T): ReadOnlyProperty<R, (P1, P2) -> T>
fun<R, T, P1, P2> weakFun(holder: WeakHolder<T>, creator: (P1, P2) -> T) = object: ReadOnlyProperty<R, (P1, P2) -> T>
```

## Usage

singleton weak property:

```kotlin
class MyClass {

  private val toolbox by weak { ToolBox() }
}
```

singleton param weak property:

```kotlin
class MyPreference private constructor(context: Context) {

  companion object {
    /**
     * Returns weak preference instance.
     */
    val getInstance by weakFun { it: Context -> MyPreference(it) }
  }
}
```