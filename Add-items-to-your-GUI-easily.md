ManuMaker has a feature that allow you to give a list of [ActionItem](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/action/AbstractActionItem.java) to an [ActionMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/action/ActionMenu.java) or a [PaginatedActionMenu](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/pagination/PaginatedActionMenu.java) (note that the action items are not the paginated items, you still need to give a list of items to paginate). The ActionMenu will handle item placement and action binding.

This system allow you to write cleaner code by splitting item click actions and item placement in multiple classes or enums.

- [Create an action menu](#create-an-action-menu)
- [Create a generic action item](#create-a-generic-action-item)
- [Create a custom action item](#create-a-custom-action-item)
- [How you can use action items](#how-you-can-use-action-items)

### Create an action menu

To create an ActionMenu, as for other types, you just need to create a class that inherit from ActionMenu and choose a constructor. In addition to the basic information, the constructor requests a list of AbstractActionItem I will show you how to create right after.

```java
public class ActionBasedMenu extends ActionMenu {

    public ActionBasedMenu() {
        super("ACTION_MENU", "Menu with actions", 45, MenuItems.getActionItems());
    }

}
```

### Create a generic action item

MenuMaker provides a generic object to create action items that can be created by instantiating a new ActionItem object. 

```java
new ActionItem(slot, action, itemStack)
```

The first argument is the slot where the item must be placed, the second one is the action to execute when a player click on the item and the last one is the item. The action must conform to the [MenuAction](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/action/MenuAction.java) functional interface. So, it can be either a lambda, a method or a class.

#### Lambda
```java
new ActionItem(22, (menu, event) -> event.setCancelled(true), new ItemStack(Material.STONE))
```

#### Method
```java
new ActionItem(22, this::stoneAction, new ItemStack(Material.STONE))
```

```java
public void stoneAction(AbstractMenu menu, InventoryClickEvent event){
    event.setCancelled(true);
}
```

#### Class
```java
new ActionItem(22, new TestAction(), new ItemStack(Material.STONE))
```

```java
public class TestAction implements MenuAction {

    @Override
    public void execute(AbstractMenu menu, InventoryClickEvent event) {
        event.setCancelled(true);
    }

}
```

### Create a custom action item

To create an other action item implementation, you can use the [AbstractActionItem](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/action/AbstractActionItem.java) abstract class.

```java
public class CustomActionItem extends AbstractActionItem {

    @Override
    public int getSlot() {
        return 22;
    }

    @Override
    public MenuAction getAction() {
        return (menu, event) -> event.setCancelled(true);
    }

    @Override
    public ItemStack getItemStack() {
        return new ItemStack(Material.STONE);
    }

}
```

### How you can use action items

A simple way to use action items is to create an enumeration attached to your menu. Here is an example that I used in the first code sample.

```java
private enum MenuItems {

    PAPER(22, (player, event) -> event.getWhoClicked().sendMessage("You clicked the paper"), new ItemStack(Material.PAPER));

    private final int slot;
    private final MenuAction action;
    private final ItemStack itemStack;

    MenuItems(int slot, MenuAction action, ItemStack itemStack) {
        this.slot = slot;
        this.action = action;
        this.itemStack = itemStack;
    }

    public AbstractActionItem getActionItem() {
        return new ActionItem(slot, action, itemStack);
    }

    public static AbstractActionItem[] getActionItems() {
        return Arrays.stream(values()).map(MenuItems::getActionItem).toArray(AbstractActionItem[]::new);
    }

}
```