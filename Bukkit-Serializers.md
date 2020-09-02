Idofront provides custom kotlinx.serialization serializers for UUID, Location, and possibly ItemStacks in the future (see [[ItemStacks]])

*See [kotlinx.serialization guide on Custom Serializers](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/serializers.md#specifying-serializer-on-a-property)*

Example:

```kotlin
@Serializable
class Data(
    @Serializable(with = LocationSerializer::class) val location: Location
)
```
Or declare the serializer once at the top of the file:
```kotlin
@file:UseSerializers(UUIDSerializer::class)

...

@Serializable
class Data(
    val location: UUID
)
```