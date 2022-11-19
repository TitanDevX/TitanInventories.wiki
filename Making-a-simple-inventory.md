# Making a simple inventory with clickable items

## Setting the title and size of the GUI.
To set the title and size, override the constructor of `TitanInv`:
```java
super(Title, size);
```
## Opening the GUI
Use the `TitanInv#open(Player player, Object[] data)` method:
```java
TitanInv.open(player, new Object[0]);
```
This will run the `init` function you override,
The data parameter is to the data you need to be passed to the `init` function, it's the only non-static way to pass variables you need to use in the `init` function.
If you are opening a *paged* GUI, you use this method:
```java
TitanInv.openPaged(player, page, data);
```

## Initializing the inventory
Override the `init` function of `TitanInv`
```java
public void init(Player player, InventoryContent content, Object[] data)
```
The `init` function is where you will be setting any content of the inventory, or change Pagination settings (later in the wiki).

## Setting content (clickable items)
To set clickable (or non-clickable) items, use one of these methods *inside* your `init` function:
```java
InventoryContent.set(int slot, ClickableItem item)

InventoryContent.fill(ClickableItem item)

InventoryContent.fillBorders(ClickableItem item)

InventoryContent.fillColumn(int column, ClickableItem item)

InventoryContent.fillRow(int row, ClickableItem item)
```

## Making (non)clickable items
To get an instance of `ClickableItem` there is a few ways:
```java
# Create a clickable item
ClickableItem.of(ItemStack, Consumer<InventoryClickEvent>)
ClickableItem.of(ItemBuilder, Consumer<InventoryClickEvent>)

# Example
ClickableItem.of(ItemBuilder.create(Material.STONE), (event) -> {

event.getWhoClicked().sendMessage("Hey! you clicked an item!);

}));

# Create an item that is not clickable:
ClickableItem.empty(ItemStack);

```


