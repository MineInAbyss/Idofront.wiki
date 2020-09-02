Idofront provides `Plugin.registerService<T>(impl: T, priority: ServicePriority)` and `getService<T>()` functions, which combines nicely with the following pattern for creating services that can be directly accessed through the class name in Kotlin, but can still be changed, for instance to add different implementations for different NMS versions.

*Read more about this on [Kotlin Docs - Implementation by Delegation](https://kotlinlang.org/docs/reference/delegation.html)*

```kotlin
interface PlayerManager {
    companion object : PlayerManager by getService()

    fun addPlayer(player: Player)
}

class PlayerManagerImpl : PlayerManager {
    //implementation
}

...

override fun onEnable() {
    registerService<PlayerManager>(PlayerManagerImpl())
}

...

fun somewhereInKotlin(){
    PlayerManager.addPlayer(player)
}

...

void somewhereInJava(){
    PlayerManager.Companion.addPlayer(player)
}
```