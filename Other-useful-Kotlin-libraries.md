### Kotlin specific

If you haven't already, check out [Awesome Kotlin](https://kotlin.link/).

The main libraries of note for Spigot are:
- kotlinx.serialization (and kaml for yaml support)
- kotlinx.coroutines
- Exposed
- SQLite
- Any Kotlin specific testing library.

### Our own stuff

- [KotlinSpice](https://github.com/MineInAbyss/KotlinSpice): A plugin that provides the stdlib, as well as some other libraries. I'd advise against using it, but a similar concept might work for you if you're making a ton of small plugins for one server.
- [guiy](https://github.com/MineInAbyss/guiy): A very alpha gui library that'll be designed for clean GUI structure through a DSL.
- [Story](https://github.com/MineInAbyss/Story): Also very alpha library for storing data on entities, locations, chunks, etc... through kotlinx.serialization

### Others' Spigot specific stuff ❤️

- [Skedule](https://github.com/okkero/Skedule): Use the BukkitScheduler with coroutines.
- [Kotlin Loader](https://github.com/steenooo/KotlinLoader/): Plugin loader that provides Kotlin, allows having a singleton main class, and avoiding getHandlers in events.

Feel free to open a PR or join the MineInAbyss Discord and ping `@Offz` if you'd like to get more stuff on this list!