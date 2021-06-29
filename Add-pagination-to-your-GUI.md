With MenuMaker you can create paginated menu easily. The process is similar to that of the AbstractMenu with some differences. This time we are going to use the [PaginatedMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/pagination/PaginatedMenu.java) abstract class that is also asking for a generic type of item to paginate.

- [Create a new paginated menu](#create-a-new-paginated-menu)
- [Create a new pagination](create-a-new-pagination)
- [Show the items for the current page](#show-the-items-for-the-current-page)

### Create a new paginated menu

Here I create a new [PaginatedMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/pagination/PaginatedMenu.java)  with `ItemStack` abstract type. This means that I will have to give my menu a list of ItemStack. Any type can be used as long as you convert it to an ItemStack on display.

```java
public class ItemListMenu extends PaginatedMenu<ItemStack> {
    ...
}
```

Now, as for the basic menus, we will have to choose a constructor. Constructors are similar to AbstractMenu constructors but require several additional pieces of information to make the paging work.

```java
public ItemListMenu() {
    super("ITEM_LIST_MENU", "Menu with random items", 45, new PaginationImpl(), getMenuItems(), 36);
}

// Create a list with 125 random minecraft items
private static List<ItemStack> getMenuItems(){
    List<ItemStack> items = new ArrayList<>();
    Material[] filtered = Arrays.stream(Material.values()).filter(Material::isItem).toArray(Material[]::new);
    for (int i = 0; i < 125; i++) {
        int material = new Random().nextInt(filtered.length);
        items.add(new ItemBuilder(filtered[material])
                .displayname("§6Item §f#"+i)
                .build());
    }
    return items;
}
```

The `PaginationImpl` is an implementation of the [Pagination](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/pagination/Pagination.java) interface. It contains both [PaginationItem](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/pagination/PaginationItem.java) that will be used to navigate between pages. The call to `getMenuItems()` returns a list of ItemStacks so the type I put in the generic type of PaginatedMenu. Finally, the last argument (36) is the amount of items that I want to show per page.

### Create a new pagination

As I just said, a paginated menu needs an implementation of the [Pagination](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/pagination/Pagination.java)interface. Here is an example of implementation.

```java
public class PaginationImpl implements Pagination {

    @Override
    public PaginationItem getPreviousItem(PaginatedMenu paginatedMenu) {
        return new PaginationItem(39, new ItemBuilder(Material.MAP).displayname("§ePrevious page")
                .lore(paginatedMenu.getCurrentPage() == 0 ? "§cYou are already on first page." : "§7Go to page §d" + paginatedMenu.getCurrentPage()).build());
    }

    @Override
    public PaginationItem getNextItem(PaginatedMenu paginatedMenu) {
        return new PaginationItem(41, new ItemBuilder(Material.MAP).displayname("§eNext page")
                .lore(paginatedMenu.getCurrentPage() == paginatedMenu.getPageAmount()-1 ? "§cYou are already on last page." : "§7Go to page §d" + (paginatedMenu.getCurrentPage() + 2)).build());
    }

}
```

### Show the items for the current page

Now that we have everything in place, we can add the items to the menus. As for the basic menus, we must override the `setContent` method. PaginatedMenu offers a method called `getPageItems()` that returns the list of items for the current page based on initial item list given in constructor and element that we want to show per page.

```java
@Override
public void setContent(Player player, Inventory inventory) {
    getPageItems().forEach(inventory::addItem);
}
```

Here I just add the items in the inventory but by using an array of int that represent the available slots for example, you can specify the slots where you want to place the items. There is an example:

```java
@Override
public void setContent(Player player, Inventory inventory) {
    int[] available = new int[] {0, 1, ..., 35};
    for(int slot : available) {
        inventory.setItem(slot, getPageItems().get(slot));
    }
}
```

To bind event on item click, you can use the same method as basic menu by overriding `onClick` method.

```java
@Override
public void onClick(InventoryClickEvent event) {
    event.setCancelled(true);
}
``` 