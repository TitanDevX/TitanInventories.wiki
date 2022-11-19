# Create auto updating inventory
To create an auto updating inventory, you do the same thing except that you extend `UpdatingInv`, instead of `TitanInv` which is a parent to `UpdatingInv`.

## Setting title, size and delay between updates
Override the constructor:
```
super(String title, int size, long delay)
```

## Updating items
You need to override `updateItems` method, which is called every `delay` automatically, passing the `data` parameter given by the opener.
```
public void updateItems(Player p, InventoryContents con)
```
You change the inventory content through the given `InventoryContents` instance with set/fill methods.

**You can also change the title with `InventoryContents.setTitle` inside the update/init function.**