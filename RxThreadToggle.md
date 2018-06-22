## API List

```kotlin
package com.ijoic.ktx.rxjava

/*
 * Single(runnable)
 */
fun execute(scheduler: Scheduler, action: Runnable): Disposable

fun io(action: Runnable): Disposable
fun compute(action: Runnable): Disposable

/*
 * Single(fun)
 */
fun execute(scheduler: Scheduler, action: () -> Unit): Disposable

fun io(action: () -> Unit): Disposable
fun compute(action: () -> Unit): Disposable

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