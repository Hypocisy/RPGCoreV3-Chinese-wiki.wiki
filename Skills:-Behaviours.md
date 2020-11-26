目录: "./../Skills"  
模块: Skills

技能体系是建立在行为(Behaviours)上的。 一个行为被定义为当某个触发器被执行时要执行的一系列动作。 技能系统是非常先进和灵活的，比大多数其他资源的系统要先进得多，但将其投入使用可以证明是一个相当大的挑战。

请检查配置示例并阅读相关文档。

# 配置行为(Behaviours)

"BLOOD_MAGIC "技能属性或 "GLOBAL_BLOOD_MAGIC "实体属性值大于等于1时，将把消耗法力转化为消耗血量。 要注意的是，与法力不同，血量保留不能完全保留血量(至少要有1点血量未保留)。

| Key & Aliases | Type | Description | Required | Variable |
| - | - | - | - | - |
| id | string | 该行为的唯一ID | no | no |
| name | string | 当前用于状态效果图标 | no | no |
| primary | boolean | acquired when first in link | no | no |
| secondary | boolean | acquired when not first in link | no | no |
| reservation-tag | string | 需要有一个标签，以备使用 | no | no |
| trigger | section or string | 必须执行的触发器 | yes | no |
| actions | list | 适用于目标的力学 | yes | yes |
| persistent | boolean | 使某种行为持久化 | no | no |
| resource.flat | integer | 统一的血量、护盾或法力值。 | no | yes |
| resource.percent | percent | 血量、护盾或法力值的消耗 | no | yes |
| resource.reservation | percent | 储备的血量或法力百分比 | no | yes |
| attribute-effect.cluster | string | 缩放实体属性效果的大小 | no | no |
| attribute-effect.effects | modifier list | 附加到实体上的属性 | no | yes |

# 关于: 暂时行为的持续性

**警告:** 持久性不是为无限期的持久性而设计的。它主要是为那些应该持续整个时间的效果而设计的，但可能会失败。当服务器关闭时，持久性会被中断，因为只有通过[[Attachment]] 机制附加的行为才能被保存。.