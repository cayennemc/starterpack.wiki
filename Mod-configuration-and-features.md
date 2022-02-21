The objects of the items must be placed in the `Items` enumeration:

```json
{
  "Items": [
    {
      "Item": {
        //your item tags...
      }
    }
  ]
}
```

Since StarterPack uses NBT to form items, you can use absolutely any tags, such as enchantments, lore, attributes, banner colors, armor, shields, book tags and much more:
```json
"Item": {
  "id": "minecraft:wooden_sword",
  "Count": 1,
  "tag": {
    "Damage": 40
  }
}
```
Sometimes it may be more convenient to use an online command generator to issue items, instead of forming the NBT tree yourself.
In this case, it is worth considering the features of JSON. Pay attention to this command to issue a shield:

`/give @p minecraft:shield{BlockEntityTag:{Base:2,Patterns:[{Color:14,Pattern:"cre"},{Color:15,Pattern:"mc"}]}}`

All attribute names should be wrapped in quotation marks when you transfer tags from a command to JSON:
```json
"Item": {
  "id": "minecraft:shield",
  "Count": 1,
  "tag": {
    "BlockEntityTag": {
    "Base": 2,
    "Patterns": [
      {
        "Color": 14,
        "Pattern": "cre"
      },
      {
        "Color": 15,
        "Pattern": "mc"
      }]
    } 
  }
}
```
It is worth noting that in some cases you can break the JSON structure:
```json
"Item": {
  "id": "apple",
  "Count": 1,
  "tag": {
    "display": {
    "Name": '[{"text": "Test item!"}]',
    "Lore": [
      '[{"text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."}]'
    ] 
    }
  }
}
```
The fact is that some validators consider the use of single quotes to be unacceptable in JSON, but nevertheless, it works if you need to give the subject a name, lore, or fill in the pages of a book.

You can also not use tabs, but it seems to me that it looks better this way.
