`ItemBuilder` is a helper class for creating `ItemStack`s.

### General usage
A new `ItemBuilder` is being created by creating a new instance:
```java
ItemBuilder builder = new ItemBuilder(Material);
```

### Methods (Basic items)
``builder.amount(int amount)``
sets the amount of items on the stack.

``builder.displayname(String name)``/``builder.displayname(Component component)``
sets the display name of the item.

``builder.lore(String... lore)``
sets the lines under the display name of the item.

``builder.customModelData(int cmd)``
sets the custom model data of the item (<= 1.20.x).

``builder.enchant(Enchantment... enchantments)``
adds a list or an array of ``Enchantment``s to the item.

``builder.flag(ItemFlag flag)``
adds a flag to the item.

``builder.flags(ItemFlag... flag)``
adds multiple flags to the item.

### Methods (special meta)
### Potions
``builder.potionColor(Color color)``
sets the color of the potion.

``builder.potionEffect(PotionEffect effect, int level)``
set the potion effect and level of the potion.

### Armor
``builder.leatherColor(Color color)``
sets the color of the armor, if it is leather.

``builder.trim(ArmorTrim trim)``
sets the armor trim of the armor.

### Player Head
``builder.owner(Player player)``
sets the head owner of the player head.

## Examples

```java
public ItemStack getPlayerHead(Player player) {
  return new ItemBuilder(Material.PLAYER_HEAD).owner(player).displayName("§aHead").build();
}

public ItemStack getArmor(Material material, ArmorTrim trim) {
  return new ItemBuilder(material).trim(trim).build();
}
```