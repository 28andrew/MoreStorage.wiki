Items in most configs can be defined as either an item type or an item with a type + extra info like name and lore. If you just need an item type, just specify the id which can be found using this [page](https://github.com/xXAndrew28Xx/MoreStorage/wiki/Item-ID-Format). If you need more info you can define an item as a section with the nodes:

| Node | Required | Explanation |
| ---- | -------- | ----------- |
| `id` or `type` | **true (most of the time)** | The type of the item. The format can be found at this [page](https://github.com/xXAndrew28Xx/MoreStorage/wiki/Item-ID-Format).
| `name` | false | The display name of this item (color codes with `&` or `§` are allowed).
| `lore ` | false | The lore line(s) of this item.