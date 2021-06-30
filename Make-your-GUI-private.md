MenuMaker has an option that allow you to add permission or other checking to menus. If the player cannot pass the test the menu will not be opened. To enable the option, we will have to add the [Restricted](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/options/Restricted.java) interface to our menu.

### Add the restricted option

```java
public class ServerMenu extends AbstractMenu implements Restricted{
    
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

    @Override
    public boolean hasPermission(Player player) {
        return false;
    }

    @Override
    public void onPermissionDenied(Player player) {

    }

}
```

As you can see, this option add two methods to override. The first one `hasPermission(Player player)` returns true if the player has access to the menu. The second one `onPermissionDenied(Player player)` is executed when a player without the permission try to access the menu.

### Implement the two methods

Here is a simple example of how we can implement the two methods.

```java
@Override
public boolean hasPermission(Player player) {
    return player.hasPermission("menu.open");
}

@Override
public void onPermissionDenied(Player player) {
    player.sendMessage("§4§lNOPE! §cPermission denied!");
}
```
 