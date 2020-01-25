`import flammpfeil.slashblade.SlashBladeRegister;`
It's SlashBladeRegister. It can register your custom SlashBlade ItemStack and AwakeBladeRecipe(WIP), and also can get other blade(WIP).
这是SlashBladeRegister，用于注册你的自定义拔刀剑的ItemStack和AwakeBladeRecipe（WIP）并且可以获取其他的拔刀剑（WIP）。

To register a custom blade ItemStack, you need use:
`SlashBladeRegister.registerCustomBlade(String name,IItemStack your_blade);`
name is **NOT** your blade's Translation Key. It's just a "Registry Name"(not Item's Registry Name) used in SlashBlade's BladeRegistry Map.
Registered ItemStack will appear on SlashBlade's Creative tab.

注册一个新的自定义拔刀剑ItemStack，需要使用下面的语句：
`SlashBladeRegister.registerCustomBlade(String name,IItemStack your_blade);`
name 不是这个刀的本地化Translation Key。 它只是一个用在拔刀剑本体的BladeRegistry Map上的"Registry Name"(不是物品的注册名)。
注册后的ItemStack会出现在拔刀剑的创造标签栏里。

AwakeBladeRecipe and GetCustomBlade are WIP. To add a recipe for your blade, please use Vanilla Crafting Table Recipe.
AwakeBladeRecipe 和 GetCustomBlade 还在 WIP 阶段。如果要给刀加一个合成表请自觉使用原版合成表。