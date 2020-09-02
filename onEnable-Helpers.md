Here's an exerpt from another plugin using some helper methods in onEnable()

For info about services, see [[Singleton Services Pattern]]

```kotlin
override fun onEnable(){
    //services register one by one
    registerService<PlayerManager>(PlayerManagerImpl())

    //registering a list of event listeners
    registerEvents(
            MovementListener,
            PlayerListener
    )

    //if using the command DSL
    MyPluginCommandExecutor
}
```