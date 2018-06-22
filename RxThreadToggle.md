## API List

```kotlin
package com.ijoic.ktx.rxjava

/*
 * Single
 */
fun execute(scheduler: Scheduler, action: Runnable): Disposable

fun io(action: Runnable): Disposable
fun compute(action: Runnable): Disposable

/*
 * Deliver execute result
 */
fun<T> execute(fromAction: () -> T, toAction: (T) -> Unit[, from: Scheduler][, to: Scheduler])
```

## Usage

single:

```kotlin
val user = User()
val userDao = UserDao()

io { userDao.insert(user) }
```

deliver:

```kotlin
// default scheduler thread: io -> main
execute({ genMessage() }, { showToast(it) })
```