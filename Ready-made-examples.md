## Custom Shield
```json
{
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
}
```
## Custom Pickaxe
Enchantments and breaking of only a certain block

```json
{
    "Item": {
    "id": "minecraft:iron_pickaxe",
    "Count": 1,
    "tag": {
        "CanDestroy": [
            "minecraft:diamond_ore"
        ],
        "Enchantments": [
            {
                "id": "minecraft:unbreaking",
                "lvl": 10
                }
            ]
    	}
    }
}
```
## Custom Book
Tooltip, Command execution, Text style
(Yes, it looks uncomfortable)

```json
"Item": {
    "id": "written_book",
    "Count": 1,
    "tag": {
	"author": "rantuhin",
	"title": "example",
	"pages": [
		'["",{"text":"Click to get ","clickEvent":{"action":"run_command","value":"/gamemode creative @p"}},{"text":"creative","bold":true,"color":"dark_aqua","clickEvent":{"action":"run_command","value":"/gamemode creative @p"}},{"text":"\n\n","color":"reset"},{"text":"Hover me","hoverEvent":{"action":"show_text","value":"Custom tooltip"}}]'
	]
    }
}
```
## Inventory slots
```json
{
  "Slot": 38,
  "Item": {
    "id": "minecraft:leather_chestplate",
    "Count": 1,
    "tag": {
      "display": {
        "color": 14800849
      },
      "Unbreakable": 1
    }
  }
}
```

