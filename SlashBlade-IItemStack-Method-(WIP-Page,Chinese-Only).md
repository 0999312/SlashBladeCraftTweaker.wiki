@ZenExpansion("crafttweaker.item.IItemStack")
`setCurrentItemName(String name)`
设置拔刀的TranslationKey,具体为item.所填name参数.name.
`setBaseAttackModifier(float attack)`
设置拔刀的初始攻击力。
`setTextureName(String texture)`
设置拔刀的材质地址，材质必须为png格式，不填后缀名。
具体地址为assets/flammpfeil.slashblade/model/所填texture参数.png
`setModelName(String model)`
设置拔刀的模型地址，材质必须为obj格式，不填后缀名。
具体地址为assets/flammpfeil.slashblade/model/所填model参数.obj
模型制作的具体细节请参阅其他资料。
`setSummonedSwordColor(int RGBcolor)`
设置拔刀的幻影剑颜色，也影响拔刀挥刀效果色。
使用RGB颜色。
`setCustomMaxDamage(int damage)`
设置拔刀的最大耐久。
`setDefaultProudSoul(int count)`
设置拔刀的默认耀魂。
`setDefaultKillCount(int count)`
设置拔刀的默认杀敌数。
`setDefaultRepairCount(int count)`
设置拔刀的默认Refine数。
`setDefaultBewitched()`
设置拔刀默认为妖刀（无附魔黄名封刀，有附魔直接为妖刀）
`setStandbyRenderType(int type)`
设置拔刀在第一格时不选中的展示状态。
`setSpecialAttackType(int type)`
设置拔刀的SA类型，参数为SA的编号。
`setSpecialEffectType(String name,int level)`
设置拔刀的SE，一次调用只会增加一个SE。
name为SE的具体名称，level为SE在多少级时触发。