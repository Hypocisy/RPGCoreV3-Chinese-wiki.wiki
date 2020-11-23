下面你可以找到一个所有硬编码属性的列表。当心它**并不是**所有属性的列表， 大量的属性将根据您的服务器配置文件生成。

## 硬编码的精确属性

你可以在这里找到**完整名称**的属性。

| 属性(Attribute) | 类型(Type) | 用法(Usage) | 默认值(Defaults) |
|-|-|-|-|
| EXP\_GAIN\_RATE | 实体 | 所获经验的加成 | 1.0 |
| EXP\_GIVE\_RATE | 实体 | 给予经验的加成 | 1.0 |
| AFFIXEXPANSION | 实体 | 词缀效果的加成 | 1.0 |
| SOCKETEXPANSION | 实体 | 镶嵌效果的加成 | 1.0 |
| IMPLICITEXPANSION | 实体 | 牵连效应的加成 | 1.0 |
| GLOBAL\_BLOOD\_MAGIC | 实体 | 所有技能均使用血魔法 | 0.0 |
| LOCAL\_BLOOD\_MAGIC | 技能 | 使用血魔法进行联动技能 | 0.0 |
| ATTACK\_SPEED | 实体 |  应用**修改器**于 [移动速度](https://minecraft.gamepedia.com/Attribute) | 0.0 |
| MOVEMENT\_SPEED | 实体 | 应用**修改器**于 [攻击速度](https://minecraft.gamepedia.com/Attribute) | 0.0 |
| KNOCKBACK\_TAKE | 实体 | 当前未使用 | 1.0 |
| KNOCKBACK\_GIVE | 实体 | 当前未使用 | 1.0 |
| SOUL\_DURATION | 实体 | 直到灵魂腐烂的 [Ticks](https://minecraft-zh.gamepedia.com/%E5%88%BB) | 600 |
| SOUL\_AMOUNT | 实体 | 一个实体的最大灵魂数量 | 20 |
| SOUL\_GIVE | 实体 | 被击杀时自己掉落灵魂的几率 | 0.1 |
| SOUL\_TAKE | 实体 | 击杀实体时获得灵魂的几率 | 0.0 |
| DODGE\_CHANCE | 实体 | 闪避抵消伤害的几率 | 0.0 |
| BLOCK\_CHANCE | 实体 | 通过格挡抵消伤害的几率 | 0.0 |
| CULLING\_CHANCE | 实体 | 在低血量时瞬杀目标的几率 | 0.0 |
| CULLING\_THRESHOLD | 实体 | 定义低血量标准 | 0.1 |
| CRIT\_CHANCE | 战斗 | 伤害达到临界值的几率 | 0.0 |
| CRIT\_DAMAGE | 战斗 | 暴击的额外伤害倍数 | 0.0 |
| CRIT\_DEFENSE | 战斗 | 减少暴击造成的伤害 | 0.0 |
| ITEM\_QUANTITY | 实体 | 掉落物品的数量 | 0 |
| ITEM\_FORTUNE | 实体 | 是否选择较低权重物品 | 0 |
| ITEM\_SKILL\_DROP | 实体 | 是否掉落怪物使用的通用技能 | 0 |
| AGGRO\_RANGE | 实体 | Range in which mob picks enemies | 8 |
| AGGRO\_RATE | 实体 | Threat against hostile mobs | 1 |
| AGGRO\_RATE | 战斗 | Multiplied with attacker threat | 1 |
| MINION\_TYPE\_LIMIT | 实体 | Concurrent summon types | 1 |
| AID\_PARENT\_ATTACK | 实体 | attack parent target | 0 |
| AID-PARENT\_DEFEND | 实体 | attack parent assaulter| 0 |
| MOB\_ATTACK\_SPEED | 实体 | melee attack rate | 0 |
| MOB\_CAST\_SPEED | 实体 | spell casts rate | 0 |
| MOB\_SHOOT\_SPEED | 实体 | shooting bows rate | 0 |
| EXP\_MULTIPLIER | 战斗 | Resulting exp multiplier | gain*give |

## Hardcoded Generated Attributes

你可以在这个列表中找到名字部分固定的属性名。

| 属性(Attribute) | 类型(Type) | 用法(Usage) | 默认值(Defaults) |
|-|-|-|-|
| CYCLE\_# | Entity | Duration until a flag cycle updates | 80 |
| SKILL\_# | Entity | Universal modifiers for an skill variable | 0 |
| SKILL\_#:# | Entity | Tagged modifiers for an skill variable | 0 |
| GLOBAL\_SKILL\_LEVEL\_# | Entity | Add to level of all skills, based on tag | 0 |
| LOCAL\_SKILL\_LEVEL\_# | Skill | Add to level of linked skills, based on tag | 0 |
| #\_AMOUNT | Entity | amount | 0 |
| #\_FLAT | Entity | flat regeneration | 0 |
| #\_PERCENT | Entity | percent regeneration | 0 |
| #\_RECOVERY | Entity | out of combat percent regeneration | 0 |
| #\_REGEN\_EFFICIENCY | Entity | regeneration multiplier | 0 |
| OVERLEECH\_DURATION\_# | Entity | leech retaining when saturated | 0 |
| MAXIMUM\_LEECH\_AS\_# | Entity | maximum leech per second | 0.2 |
| LEECH\_AS\_#\_# | Entity | Resource leeched from element | 0.0 |
| INSTANT\_LEECH\_AS\_#\_# | Entity | Instant resource leeched from element | 0.0 |
| LEECH\_AS\_#\_# | Combat | Resource leeched from element | 0.0 |
| INSTANT\_LEECH\_AS\_#\_# | Combat | Instant resource leeched from element | 0.0 |
| CRIT\_CHANCE\_# | Entity | Chance for type damage to be critical | 0.0 |
| CRIT\_DAMAGE\_# | Entity | Extra damage multiplier with type crits | 0.0 |
| CRIT\_DEFENSE\_# | Entity | Less damage taken from type  crits | 0.0 |
| DEAL\_#\_AS\_# | Entity | Attacker converts from element to element | 0.0 |
| DEAL\_#\_AS\_# | Combat | Attacker converts from element to element | 0.0 |
| TAKE\_#\_AS\_# | Entity | Defender converts from element to element | 0.0 |
| TAKE\_#\_AS\_# | Combat | Defender converts from element to element | 0.0 |
| GAIN\_#\_AS\_# | Entity | Attacker gains different element as extra damage | 0.0 |
| GAIN\_#\_AS\_# | Combat | Attacker gains different element as extra damage | 0.0 |