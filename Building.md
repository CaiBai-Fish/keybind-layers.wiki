# 构建与测试

## 构建

两个工程是独立的 Gradle 构建，工具链要求不同，因此需要分别构建：

```powershell
# NeoForge 1.21.1（Gradle 9.3.0 + ModDevGradle，JDK 21）
cd neoforge-1.21.1
.\gradlew.bat build

# Fabric 1.21.1（Gradle 9.8.1 + Loom；运行 Gradle 的 JVM 必须是 JDK 25）
cd fabric-1.21.1
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-25.3.6'
.\gradlew.bat build
```

也可一次构建两者：`.\build-all.ps1`（会自动为 Fabric 工程定位 JDK 25）。

产物分别位于 `neoforge-1.21.1/build/libs/` 与 `fabric-1.21.1/build/libs/`。

**为什么 Fabric 侧需要 JDK 25**：Loom 1.18 的 class 文件版本要求**运行 Gradle 的 JVM** 至少为
Java 25，而编译目标仍是 toolchain 的 JDK 21（由 foojay 解析器自动获取）——两者并非同一个 JVM。
缺少 JDK 25 时会报 `Dependency requires at least JVM runtime version 25`。

在开发环境中运行客户端（会启动一个已加载本 mod 的游戏）：

```powershell
.\gradlew.bat runClient
```

## 测试

`neoforge-1.21.1` 中有一组 JUnit 测试，仅覆盖 `shared/core` 的纯逻辑，**不启动游戏**：

```powershell
cd neoforge-1.21.1
.\gradlew.bat test
```

覆盖内容包括：层级增删改与 id 校验、删除后的引用回退、配置来源与 API 来源的隔离、
内置层级保护与深度不可覆盖、默认适配表内容，以及各项判定开关。
`gradlew build` 也会一并执行测试。

## 目录结构

```
Keybind Layers/
├── shared/                     两个工程共用的源码与语言文件
│   ├── java/caibai_fish/keybindlayers/
│   │   ├── core/               纯逻辑：层级模型、判定规则、配置读写（不依赖 MC）
│   │   ├── api/                对外 API
│   │   └── client/             MC 桥接、配置管理，以及各加载器的注入点
│   ├── java121/                1.21.1 专属的界面代码（标签栏、层级管理界面）
│   └── resources/assets/keybindlayers/lang/
├── neoforge-1.21.1/            ModDevGradle 2 工程（Gradle 9.3.0 / JDK 21）
├── fabric-1.21.1/              Fabric Loom 工程（Gradle 9.8.1 / JDK 25 + toolchain 21）
└── tools/verify-container/     跨版本实机验证的模板与说明
```

`shared/java` 中不允许出现任何加载器的类型（`net.neoforged` / `net.fabricmc`）：加载器特有的
实现一律通过注入点提供，由各工程的入口类在客户端初始化时装配。这样同一份核心逻辑可被两个
加载器编译。`shared/java121` 存放仅 1.21.1 使用的界面代码。

## 实机验证

`tools/verify-container/` 是一套「取一份已编译好的 jar，在任意 NeoForge 版本上实机运行一遍」的
模板：它会自动打开「选项 → 控制」、截图并退出，用于判断某个已编译的 jar 能否在其它 Minecraft
版本上运行。用法见该目录下的 README。
