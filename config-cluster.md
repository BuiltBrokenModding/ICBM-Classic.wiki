# Cluster Configuration

## Configs

* `health` of the missile when spawned, only impacts newly created. Missiles spawn before or via other mods will continue to have different values
* `item_ban_allow` controls supported items for insertion into cluster missile. See ([Item Ban/Allow Section](#item-ban-allow-list)
* `item_sizes` controls volume size of items when inserted into cluster missile. See ([Item Sizes Section](#item-sizes)

## Item Sizes

Field `item_sizes` provides a way to customize the size/weight of an item for insertion into a cluster. It supports [ItemStack Configration](https://github.com/BuiltBrokenModding/ICBM-Classic/wiki/config-itemstack) with value being size. Only supports whole numbers `3` and will error out if provided decimal entries such as `3.5`.

## Item Ban Allow List

Allows customization of which items are permitted for insertion into cluster missiles. Doesn't modify existing cluster missiles but will prevent creation of new versions.

Set `ban` to true to use the item list as a disallow and false as only allow.

Field `list` can be used to add items. It supports [ItemStack Configration](https://github.com/BuiltBrokenModding/ICBM-Classic/wiki/config-itemstack) with `value` being option disable entry. If disabled the entry will be ignored and not used for ban/allow. Useful for large lists where a server/modpack may want to remember entries for later.