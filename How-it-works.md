# 工作原理

## 默认行为

默认配置开箱可用，无需手动设置：

| 原版分类 | 归入层级 |
|---|---|
| `key.categories.movement` / `gameplay` / `misc` | `gameplay`（游戏内操作） |
| `key.categories.ui` / `inventory` / `creative` / `multiplayer` | `interface`（界面） |
| 其它（mod 自己的分类） | 每个分类各自成层（策略 `own_layer`） |

原版按键**只分两层**：能在游戏内直接生效的（移动、攻击、跳跃、截图）归「游戏内操作」；
需要打开或操作界面的（背包、聊天、命令、进度、社交屏幕）归「界面」，以免原版分类把标签栏占满。
mod 按键则优先采用其自身声明的作用域，见下文。

即：**跨层级的同键不再报冲突，同一层级内部的同键照旧报冲突。**

## 默认分层是怎么定的

三条来源，优先级由高到低：

1. **配置中的显式条目**（`categories` / `mappings`）——以此为准，下文的内置适配表也属于这一层；
2. **按键自身声明的作用域**（`useDeclaredKeyContext`）——NeoForge 的 `IN_GAME` / `GUI`，
   仅当配置中未写明该按键时才会走到这一步；
3. **未知分类策略**（`unknownCategoryPolicy`）——兜底，默认每个分类各自成层。

### 原版按键按用途细分（`mappings`）

原版按键没有作用域声明（全部为 `UNIVERSAL`），只能按分类手工归层。根据「简化标签栏」的要求，
**原版只分两层**：

| 原版分类 | 归到 | 理由 |
|---|---|---|
| `movement` / `gameplay` / `misc` | **游戏内操作** | 移动、攻击、跳跃，以及截图这类随时可按的键，都会与其它游戏内操作同时响应 |
| `ui` / `inventory` / `creative` / `multiplayer` | **界面** | 打开背包、聊天、命令、进度、社交屏幕，都是打开或操作界面时才生效 |

仅少数按键与所属分类不一致，通过单键覆盖修正：`key.advancements`（进度，打开 GUI）归「界面」，
`key.drop` / `key.swapOffhand` 归「游戏内操作」。

内置层级中仍保留 `system` / `inventory` / `social` 等——配置可随时将按键指回这些层级，
只是默认没有按键落在上面，因此不出现在标签栏。

### mod 按键分三类处理

实测（安装 JEI / JourneyMap / Mekanism / Xaero's，共 97 个 mod 按键），按键声明作用域的情况
可分为三类，处理方式各不相同：

| mod | 处理方式 | 原因 |
|---|---|---|
| **Mekanism** | 自动判定 | 10 个键全部声明了标准作用域（`IN_GAME` / `GUI`），而且比手工更准：`key.mekanism.module_tweaker` 手工版曾误判成 `interface`，实际声明是 `IN_GAME` |
| **JEI** | 自动判定，**各自成层** | 用的是自定义 context（`JeiForgeKeyConflictContexts`），判断的是「当前屏幕是不是 JEI 界面」。这类按**作用域类型**分开成层：JEI 界面的键一层，与别的 mod 界面互不冲突 |
| JourneyMap | 适配表：小地图组 → `gameplay`，全屏组 → `interface` | 同组里混着 `UNIVERSAL` 按键，只靠自动判定会把同一组拆到两个层级 |
| Xaero's Minimap | 适配表：整组 → `gameplay`，3 个打开界面的键 → `interface` | 30 个键全是 `UNIVERSAL`，没有任何声明 |
| Xaero's World Map | 适配表：整组 → `interface` | 同上 |

**为什么自定义 context 要各自成层**：不同 mod 的界面永远不会同时打开。若将它们统一压入
`interface` 层，「JEI 的悬停查配方」与「Mekanism 的模块详情」绑定同一个键时就会标红——这属于
**假冲突**，正是本 mod 要消除的情形。而同一个界面内的按键确实会同时生效，因此保持同层。

未适配且无作用域声明的 mod 一律落到 `unknownCategoryPolicy`（默认每个分类各自成层），
因此**不会**因为缺少适配而产生跨 mod 的假冲突。
