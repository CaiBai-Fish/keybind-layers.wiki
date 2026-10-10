# 工作原理

## 默认行为

开箱即用，无需配置：

| 原版分类 | 归入层级 |
|---|---|
| `key.categories.movement` / `gameplay` / `misc` | `gameplay`（游戏内操作） |
| `key.categories.ui` / `inventory` / `creative` / `multiplayer` | `interface`（界面） |
| 其它（mod 自己的分类） | 每个分类各自成层（策略 `own_layer`） |

原版按键**只分两层**：能在游戏内直接生效的（移动、攻击、跳跃、截图）归「游戏内操作」；
要打开或操作界面的（背包、聊天、命令、进度、社交屏幕）归「界面」——免得原版把标签栏占满。
mod 按键则优先采用它们自己声明的作用域，见下文。

也就是说：**跨层级的同键不再报冲突，同一层级内部的同键照旧报冲突。**

## 默认分层是怎么定的

三条来源，优先级从高到低：

1. **配置里的显式条目**（`categories` / `mappings`）——玩家写什么就是什么，下面的内置适配表也在这一层；
2. **按键自己声明的作用域**（`useDeclaredKeyContext`）——NeoForge 的 `IN_GAME` / `GUI`，
   只有配置里没写过的按键才会走到这一步；
3. **未知分类策略**（`unknownCategoryPolicy`）——兜底，默认每个分类各自成层。

### 原版按键的按用途细分（`mappings`）

原版按键没有作用域声明（全是 `UNIVERSAL`），只能按分类手工归层。按需求「简化标签栏」，
**原版只分两层**：

| 原版分类 | 归到 | 理由 |
|---|---|---|
| `movement` / `gameplay` / `misc` | **游戏内操作** | 移动、攻击、跳跃，以及截图这类随时可按的键，都会与其它游戏内操作同时响应 |
| `ui` / `inventory` / `creative` / `multiplayer` | **界面** | 打开背包、聊天、命令、进度、社交屏幕，都是打开或操作界面时才生效 |

只有几个键与所属分类不一致，用单键覆盖修正：`key.advancements`（进度，打开 GUI）归「界面」，
`key.drop` / `key.swapOffhand` 归「游戏内操作」。

内置层级本身仍保留 `system` / `inventory` / `social` 等——配置里随时可以把按键指回去，
只是默认没有按键落在上面，所以不出现在标签栏。

### mod 这边是分情况处理的

实测（装 JEI / JourneyMap / Mekanism / Xaero's，共 97 个 mod 按键），按键声明作用域的情况
分三类，处理方式也不同：

| mod | 处理方式 | 原因 |
|---|---|---|
| **Mekanism** | 自动判定 | 10 个键全部声明了标准作用域（`IN_GAME` / `GUI`），而且比手工更准：`key.mekanism.module_tweaker` 手工版曾误判成 `interface`，实际声明是 `IN_GAME` |
| **JEI** | 自动判定，**各自成层** | 用的是自定义 context（`JeiForgeKeyConflictContexts`），判断的是「当前屏幕是不是 JEI 界面」。这类按**作用域类型**分开成层：JEI 界面的键一层，与别的 mod 界面互不冲突 |
| JourneyMap | 适配表：小地图组 → `gameplay`，全屏组 → `interface` | 同组里混着 `UNIVERSAL` 按键，只靠自动判定会把同一组拆到两个层级 |
| Xaero's Minimap | 适配表：整组 → `gameplay`，3 个打开界面的键 → `interface` | 30 个键全是 `UNIVERSAL`，没有任何声明 |
| Xaero's World Map | 适配表：整组 → `interface` | 同上 |

**为什么自定义 context 要各自成层**：不同 mod 的界面永远不会同时打开，把它们统统压进
`interface` 层，会让「JEI 的悬停查配方」和「Mekanism 的模块详情」绑同一个键时标红——那是
**假冲突**，恰恰是本 mod 该消灭的。而同一个界面里的键确实会同时生效，所以保持同层。

没适配到、也没有声明的 mod 一律落到 `unknownCategoryPolicy`（默认每个分类各自成层），
所以**不会**因为没适配就报出跨 mod 的假冲突。
