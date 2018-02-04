# Minecraft Item Type Format

Keeping 1.13 support in mind, this plugin uses the namespaced format. Every item in Minecraft has a unique id to it, which starts with `minecraft:` (minecraft is the namespace). When entering these names into configurations, the `minecraft:` part is optional.

# Finding the id of an item

You can find the id of an item by hovering over it in your inventory.
![Creative Inventory open while hovering over an item.](https://i.imgur.com/dVFs0WD.png)

# Custom Chest Ids

Custom chests may be referenced via `chest:ID` (`chest` namespace, which is not optional unlike `minecraft`) where `ID` is the id of the chest as defined in `chests.yml`.