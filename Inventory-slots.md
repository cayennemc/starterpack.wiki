## Slots
You may want to give the player armor or shield in special slots, rather than in the general inventory. 
In this case, you must specify a specific slot in the item configuration:
```json
{
    "Slot": 40,
    "Item": {
      "id": "shield",
      "Count": 1
     }
}
```
You can choose not to specify a slot at all, in which case the item will be automatically added to any available slot.

## Slot table
This table will help you:

![Image](https://user-images.githubusercontent.com/60667805/155735724-839400d1-64df-434a-af28-9af57f965aee.png)
