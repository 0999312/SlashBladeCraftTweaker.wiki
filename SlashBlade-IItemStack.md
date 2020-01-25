Generally, to define an ItemStack for a SlashBlade in your ZS scripts, you need to use the item `<flammpfeil.slashblade: slashbladenamed: 0>` (anonymity-nameless-).
You can also use other items according to different needs, such as using the XXX:XXX in order to use certain item characteristics. It is best to use an item that extends ItemSlashBladeNamed (All Addon except The Last Smith and Tinker's SlashBlade)
Here is a var using chained calls for reference:
`var new_blade as IItemStack = <flammpfeil.slashblade:slashbladenamed:0>.setCurrentItemName("presented_by_zaia").setBaseAttackModifier(913.0F).setTextureName("named/dios/dios").setModelName("named/dios/dios");`

For all available methods, please see [SlashBlade IItemStack Method](https://github.com/0999312/SlashBladeCraftTweaker/wiki/SlashBlade-IItemStack-Method-(WIP-Page,Chinese-Only))

通常，在你的ZS里定义一个拔刀剑的ItemStack需要使用`<flammpfeil.slashblade:slashbladenamed:0>`这个物品（无铭无名的物品）。
根据不同需要也可以使用其他的物品，例如为了使用某些物品特性而使用来自XXX附属的XXX刀，最好使用继承了ItemSlashBladeNamed的物品（通常附属的新增拔刀剑物品都会继承这个类，除了最后的太刀匠人和刀锻冶匠魂）
这里有一个利用链式调用的定义，可供参考：
`var new_blade as IItemStack = <flammpfeil.slashblade:slashbladenamed:0>.setCurrentItemName("presented_by_zaia").setBaseAttackModifier(913.0F).setTextureName("named/dios/dios").setModelName("named/dios/dios");`

目前所有可用方法请看[SlashBlade IItemStack Method](https://github.com/0999312/SlashBladeCraftTweaker/wiki/SlashBlade-IItemStack-Method-(WIP-Page,Chinese-Only))