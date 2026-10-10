# 给其它 mod 的 API

包 `caibai_fish.keybindlayers.api.KeybindLayersApi`（纯 Java，无 Minecraft 类型，可安全软依赖）：

```java
// 注册自己的层级（order 越小越底层，仅影响排序）
KeybindLayersApi.registerLayer("aircraft", 130);

// 把整个分类归入某层级
KeybindLayersApi.assignCategory("key.categories.myvehicles", "vehicle");

// 只把分类里的某个按键挪层（优先级高于分类级）
KeybindLayersApi.assignMapping("key.categories.myvehicles", "key.myvehicles.landing_gear", "aircraft");
```

未安装本 mod 时先判断再调用：

```java
// NeoForge
if (ModList.get().isLoaded("keybindlayers")) { ... }

// Fabric
if (FabricLoader.getInstance().isModLoaded("keybindlayers")) { ... }
```

通过 API 声明的归属**不会**被配置重载清掉——配置重载只清除来自配置文件的那部分赋值
（`LayerRules.clearConfigAssignments()`），API 来源的声明保持不动。
