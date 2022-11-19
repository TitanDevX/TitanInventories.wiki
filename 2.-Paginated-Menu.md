# Creating a paginated menu
To create a paginated menu, you make a normal menu except you set pagination inside `init` function.

 ## Setting pagination of GUI

You can set the page manager of your inventory as follows:
```java
setPagination(Pagination)
```

## Getting an instance of pagination
You can get an instance of pagination with the constructor:
```java
new Pagination(int itemsPerPage, boolean isBoxed)
```
The two parameters are settings for the pagination.
`itemsPerPage` is the max item amount per page.
`isBoxed` if true makes it layout the items each page in nice way skipping borders.

## Setting the items of the pagination
After you set the pagination, you need to set items of it:
```java
Pagination.setItems(List<ClickableItem> items);
``` 
This should be given all of the items of all pages.

## Opening Next & Previous pages
If you want to put items to navigate to (next/previous) page, `TitanInv` has two methods to automatically set them:
```java
TitanInv.setNextPageButton(int slot, ClickableItem);
TitanInv.setPreviousPageButton(int slot, ClickableItem);
```

But if you want to make them manually you can open a page with the special method:
```
TitanInv.openPage(Player, int page)
```
Note that this is different than the `openPaged` method, this method is used to navigate to pages while the inventory has been already initializing, in the other ways, it doesn't call `init` function as opposite to the `openPaged` method which both initialize (runs `init` method) the inventory and opens it .

