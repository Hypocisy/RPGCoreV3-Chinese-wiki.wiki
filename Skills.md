目录: "./../Skills"  
模块: Skills

技能就是指一系列的行为. 一个行为是由一个触发器组成的 (判断什么时候该发生什么事) 和一系列行动 (告诉谁应该发生什么.) 只要掌握好本模块，本模块就会变得非常强大. 一个定义的例子是"当一个玩家受伤时, 其所有的盟友都应该恢复血量。"

# 通用技能配置

技能的通用配置。

| 关键字(key) | 类型(type) | 描述(Desc) |
|-|-|-|
| id | string | 技能的唯一ID |
| enchant | section | [[Items: Enchantments]] 配置|
| name | string | 技能的显示名称 |
| lore | string list | 技能的描述 |
| level-scaling | string list | tags that can scale the level (玩家等级要求不受影响) |
| variable-register | section | [[Skills: Variables]] 注册了的技能变量 |
| behaviours | section | [[Skills: Behaviours]] 定义技能 |
| mechanics | section | [[Skills: Mechanics]], 用于复杂的Mechanics |
| targetters | section | [[Skills: Targetters]], 用于复杂的目标 |
| requirement-configuration | integer list | 对玩家的等级要求，不受额外等级的影响。 |
| level-configuration | integer list | 技能升级到下一级的经验 |

# 技能的组成部分
| | | |
|-|-|-|
| [[Skills: Behaviours]] | [[Skills: Triggers]] | [[Skills: Mechanics]] |
| [[Skills: Targetters]] | [[Skills: Conditions]] | [[Skills: Itemization]] |
| [[Skills: Effect Cluster]] | [[Skills: Levelling]] | [[Skills: Variables]] |