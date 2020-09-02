### Item Meta

Mutating item meta can be done cleanly as follows:

```kotlin
itemStack.editItemMeta{
    isUnbreakable = true
    setDisplayName("Custom name")
}
```

This will get the item meta, edit it, and set it back on the itemStack for you!

### Serialization

Idofront provides a wrapper for ItemStacks, `SerializableItemStack`, which allows you to use ktx.serialization for clean serialization of ItemStacks. Do note, its format is completely different from Bukkit's, and covers very little item metadata. Only use it to deserialize items for now, as it is very likely some data will be lost while trying to serialize an ItemStack. 

A separate custom serializer for ItemStacks that uses Bukkit's method directly might be added in the future, but this is a little complicated to get working, help would be appreciated.