MenuMaker has an option that allow you to create a menu with multiple sub-menus. Using the [Backable](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/options/Backable.java) option, you can for example open a menu from another and then go back to the previous one.

To enable that system, you just have to add the option to an existing menu. Let's try with the menu where created in the [Create a basic GUI](https://github.com/Kauzas/menumaker/wiki/Create-a-basic-GUI) and [Add pagination to your GUI](https://github.com/Kauzas/menumaker/wiki/Add-pagination-to-your-GUI) tutorials.

### Add the back option

Here is the code we created for the paginated menu. We will add a back item to go to the main server menu. To add the option we just need to add the [Backable](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/options/Backable.java) interface to the class.

```java
public class ItemListMenu extends PaginatedMenu<ItemStack> implements Backable {
    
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

    @Override
    public void setContent(Player player, Inventory inventory) {
        getPageItems().forEach(inventory::addItem);
    }

    @Override
    public ItemStack getBackItem() {
        return new ItemBuilder(Material.ARROW).displayname("§cBack to main").build();
    }

    @Override
    public int getBackSlot() {
        return 36;
    }

    @Override
    public AbstractMenu getBackDestination() {
        return new ServerMenu();
    }

}
```

As you can see, the Backable option add three methods to override. The first one `getBackItem()` defines the item that will be displayed as back button. The second one `getBackSlot()` defines the slot where the back item will be placed and the last one `getBackDestinaton()` defines the destination menu that will be displayed on click to the icon.

### Change the server menu

Now we just have to change our `ServerMenu` to open the `ItemListMenu` by clicking an item.

```java
public class ServerMenu extends AbstractMenu {
    
    public ServerMenu() {
        super("SERVER_MENU", "Server menu", 45);
    }

    @Override
    public void setContent(Player player, Inventory inventory) {
        inventory.setItem(22, new ItemBuilder(Material.MAP)
                .displayname("§6§lGO TO ITEM LIST")
                .lore("§7Open item list menu.")
                .build());
    }

    @Override
    public void onClick(InventoryClickEvent inventoryClickEvent) {
        Player player = (Player) inventoryClickEvent.getWhoClicked();
        if(inventoryClickEvent.getSlot() == 22) {
            new ItemListMenu().display(player);
        }
    }

}
```

Here is the final result:

![Menu](https://www.spigotmc.org/attachments/ezgif-com-gif-maker-1-gif.630771/)