## API List

```kotlin
package com.ijoic.ktx.util

/*
 * Convert to json object/array
 */
fun String?.toJSONObject(): JSONObject?
fun String?.toJSONArray(): JSONArray?
```

## Usage

convert to json object/array:

```kotlin
val text = "{}"
val json = text.toJSONObject()
```