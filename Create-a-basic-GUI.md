# Create a basic GUI

MenuMaker can make both simple and complex menus. Here I will show you how to create the simplest of menus and thus teach you the basics of the library. In this tutorial i will create a main server menu to show you how to use it.

- [Creating a new menu](#creating-a-new-menu)
- [Registering and showing the menu](#registering-and-showing-the-menu)

### Creating a new menu

First, all menus must inherit in some way from the [AbstractMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/AbstractMenu.java) class. So, lets create a class that extends [AbstractMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/AbstractMenu.java).

```java
public class ServerMenu extends AbstractMenu {
    ...
}
```

After creating your class, you will have to choose a constructor. [AbstractMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/AbstractMenu.java)has two different ones. The first one allow you to choose the size of the menu and the second one offers you the possibility to choose the type of menu.

So, lets override a constructor.

```java
public class ServerMenu extends AbstractMenu {
    
    public ServerMenu() {
        super("SERVER_MENU", "Server menu", 45);
    }

}
```

This constructor ask for a menu identifier which must be unique and static. Otherwise, the menu cannot be saved. It also asks for the menu title and size.

As AbstractMenu is an abstract class, it has methods that must be implemented. So, we are now going to implement the setContent and onClick methods that will allow us to put content in our menu and to bind a behavior to it. In the exemple I will use an ItemBuilder class, feel free to create items as you want.

```java
public class ServerMenu extends AbstractMenu {
    
    public ServerMenu() {
        super("SERVER_MENU", "Server menu", 45);
    }

    @Override
    public void setContent(Player player, Inventory inventory) {
        // Add items in the inventory given in argument
        inventory.setItem(22, new ItemBuilder(Material.MAP)
                .displayname("§6§lYOUR BALANCE")
                .lore("§7Show your balance in chat.")
                .build());
    }

    @Override
    public void onClick(InventoryClickEvent inventoryClickEvent) {
        Player player = (Player) inventoryClickEvent.getWhoClicked();
        // Add a behavior to the item you've just added 
        if(inventoryClickEvent.getSlot() == 22) {
            player.sendMessage("§7Your balance is: " + player.getBalance() + "$");
        }
    }

}
```

### Registering and showing the menu

You have now created a simple GUI menu. All you have to do is to register it and display it to a player. Let's register the menu to the [MenuRegisterer](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/MenuRegisterer.java) created in your main class.

```java
@Override
public void onEnable() {
    Registerer<AbstractMenu> menuRegisterer = new MenuRegisterer();
    Bukkit.getPluginManager().registerEvents(new MenuMakerListener(menuRegisterer), this);
    menuRegisterer.register(new ServerMenu());
    ...
}
```

Now that the menu is registered, let's create a command to display it.

```java
public class TestCommand implements CommandExecutor {

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        new ServerMenu().display((Player) sender);
        return false;
    }

}
```