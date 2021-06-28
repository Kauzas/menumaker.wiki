# Setup the library

To make the MenuMaker library work you will have to setup the event handling in your own plugin and create a menu registerer to make it work. To do this you just have to create a [MenuRegisterer](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/MenuRegisterer.java) instance or create your own using [Registerer](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/Registerer.java) generic interface with AbstractMenu generic type. Finally you will have to register the [MenuMakerListener](https://github.com/Kauzas/menumaker/blob/main/src/main/java/be/kauzas/menumaker/listeners/MenuMakerListener.java) event listener in your plugin.

### Instantiating the registerer

```java
@Override
public void onEnable() {
    Registerer<AbstractMenu> menuRegisterer = new MenuRegisterer();
    ...
}
```

This registerer will be used to register every menu you create so it can be handled by the inventory click event.


### Registering the listener

```java
@Override
public void onEnable() {
    Registerer<AbstractMenu> menuRegisterer = new MenuRegisterer();
    Bukkit.getPluginManager().registerEvents(new MenuMakerListener(menuRegisterer), this);
    ...
}
```

### Registering a new menu

```java
@Override
public void onEnable() {
    Registerer<AbstractMenu> menuRegisterer = new MenuRegisterer();
    Bukkit.getPluginManager().registerEvents(new MenuMakerListener(menuRegisterer), this);
    menuRegisterer.register(new YourAbstractMenu());
    ...
}
```

The inventory click event can now handle your menu [onClick](https://github.com/Kauzas/menumaker/blob/51ab9e225153f8e36f39efcf23279efebec13ba4/src/main/java/be/kauzas/menumaker/AbstractMenu.java#L159) method.