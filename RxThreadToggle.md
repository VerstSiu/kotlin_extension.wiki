## API List

```kotlin
package com.ijoic.ktx.rxjava

/*
 * Single
 */
fun AsyncLooper.execute(scheduler: Scheduler, action: () -> Unit): Disposable

fun AsyncLooper.io(action: () -> Unit): Disposable
fun AsyncLooper.compute(action: () -> Unit): Disposable

/*
 * Deliver execute result
 */
fun<T> AsyncLooper.execute(fromAction: () -> T, toAction: (T) -> Unit[, from: Scheduler][, to: Scheduler])
```

## Usage

single:

```kotlin
val user = User()
val userDao = UserDao()

AsyncLooper.io { userDao.insert(user) }
```

deliver:

```kotlin
// default scheduler thread: io -> main
AsyncLooper.execute({ genMessage() }, { showToast(it) })
```