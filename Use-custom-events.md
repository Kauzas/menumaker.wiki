MenuMaker offers custom events that you can use.

| Event type  | Description |
| ------------- | ------------- |
| MenuOpenEvent  | Called when a player open a menu  |
| MenuPermissionDeniedEvent  | Called when a player try to access a menu without the permission |
| MenuClickEvent  | Called when a player click on a menu |
| MenuBackEvent | Called when a player go back to an other menu |
| MenuPageChangeEvent  | Called when a player change of page |

### Example of usage

```java
@EventHandler
public void onMenuOpen(MenuOpenEvent event) {
    Player player = event.getPlayer();
    player.playSound(player.getLocation(), Sound.ITEM_CHORUS_FRUIT_TELEPORT, 1.0f, 1.0f);
}
```