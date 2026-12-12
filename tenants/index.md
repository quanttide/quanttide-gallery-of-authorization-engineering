# 租户

量潮体系里已有的租户。判断一条边界成不成立，看它有没有自己的资源、成员与账单，而不是看有没有一份人名名单。

## 名单

| name | label |
|:--|:--|
| `quanttide` | 量潮开源社区 |
| `quanttide-alliance` | 量潮创新联盟 |
| `quanttide-tech` | 量潮科技 |
| `quanttide-founder` | 量潮创始人 |
| `quanttide-academy` | 量潮实训基地 |
| `quanttide-class` | 量潮课堂社区 |

## 成员示例

| 成员 | 属于 | 角色 |
|:--|:--|:--|
| `iGuo` | `quanttide`、`quanttide-alliance`、`quanttide-tech`、`quanttide-founder` 四个 | 默认所有者（owner） |

同一账号可以分属多条租户，角色在每个租户内各自成立。创始人不在实训基地（`quanttide-academy`）与课堂（`quanttide-class`）里。

成员的归属按租户逐条记录，不能从一个租户推导出另一个：

- 量潮科技（`quanttide-tech`）：所有人的默认成员，创始人也在内。
- 其他租户：成员一般是该租户自己的人，不默认互相加入。
- 交叉任职是例外，且要实际记上：实训基地的成员会在联盟任职。

## 结论

租户都是主体，不是资源实例：创始人以一人公司（OPC）的形态出现，量潮课堂社区是社区形态的组织，不是某一门课。资源、成员、账单全部落在主体里，自然人只以操作人身份出现，不直接持有资源。
