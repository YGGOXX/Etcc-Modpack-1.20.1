# Etcc 1.20.1 Forge 深度光影性能优化整合包 (`v1.0.0`)

> **Minecraft 版本**：`1.20.1` ｜ **加载器**：`Forge 47.4.23` ｜ **Java 要求**：`Java 17` 或 `Java 21`（推荐 Java 21 + 分代 ZGC）  
> **打包格式**：标准 **MCBBS (`mcbbs.packmeta`) + CurseForge (`manifest.json`) 双兼容整合包**，支持 **PCL2 / HMCL / Prism / BakaXL / FCL** 一键拖拽导入！

---

## 一、下载整合包（416.52 MB）

- **GitHub 官方原链**：  
  https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip
- **中国大陆高速加速镜像**：Release 上传完成后将在下方填入实测可用的直链（请先查看本仓库最新 Release 说明）。

### 文件校验（SHA-256）
```text
5A89B8391C0A14E0A9629C8A14E26B24CDBA8C26D82F01AF185E6A829B94C2BE  Etcc-1.20.1-Forge-Optimized-v1.0.0.zip
```

---

## 二、一键安装教程（PCL2 / HMCL，零门槛）

1. 从上方链接下载 `Etcc-1.20.1-Forge-Optimized-v1.0.0.zip`（**不要解压**）。
2. 打开 **PCL2** 或 **HMCL** 启动器，将下载好的 `.zip` 文件**直接拖入启动器窗口**。
3. 在弹出的整合包安装界面输入版本名（如 `Etcc`），点击确认安装：
   - 启动器会自动从国内 **BMCLAPI** 镜像高速补全原版 `1.20.1` 与 `Forge 47.4.23`；
   - 自动部署全部 **84 个模组**、**TaCZ 枪包**、**3 套光影包** 与已调优配置。
4. **内存建议**：
   - 16 GB 物理内存：分配 **6 GB ~ 8 GB**（`6144M` ~ `8192M`）；
   - 32 GB 物理内存：分配 **8 GB**（切勿盲目分配 12GB+，避免系统内存吃紧与 GC 停顿）。

### 进阶：Java 21 玩家推荐启动参数（大幅降低 1% Low 掉帧）
整合包默认内置兼容 **Java 17 & Java 21** 的低停顿 G1GC 参数，开箱即用。如果你的启动器使用的是 **Java 21**（如 Microsoft OpenJDK 21 / Temurin 21 / Zulu 21），建议在版本设置中把 JVM 参数替换为分代 ZGC（几乎消除 GC 卡顿）：

```text
-Xms4096m -XX:SoftMaxHeapSize=6144m -XX:+UseZGC -XX:+ZGenerational -XX:+DisableExplicitGC -XX:ConcGCThreads=3 -XX:ParallelGCThreads=6 -XX:+UseStringDeduplication -XX:+ZUncommit -XX:ZUncommitDelay=300
```

---

## 三、内置光影说明（默认已开启极速优化版）

| 光影包 | 特点与适用场景 |
| :--- | :--- |
| **`Body Camera Shader - V1.6.0-极速优化版.zip`**（默认启用） | 保留原版执法记录仪风格，深度修复 81-tap Bloom 死循环与 `shaders.properties` 失效 Pass，加入阴影早退/旋转 PCF/黑边早退，大幅提升帧率并降低显存与 GPU 负载 |
| **`Body Camera Shader - V1.6.0-简体中文内嵌版.zip`** | 原版完整保留，方便随时切换对比 |
| **`MakeUp-UltraFast-9.5d.zip`** | 超轻量写实光影（已预配极速档），适合核显或入门独显追求最高帧率 |

---

## 四、核心优化与冲突清理摘要

详细改动与实机测试数据请参阅 [CHANGELOG.md](./CHANGELOG.md)。

- **新增性能模组（Modrinth 官方 1.20.1 Forge）**：`Colorwheel`（Flywheel × Oculus 光影硬件实例化）、`EntityCulling`、`ImmediatelyFast`、`BadOptimizations`、`Clumps`、`spark`；并将 `ModernFix` 更新至 `5.28.14`。
- **移除冲突/重复模组**：移除 `KryptonReforged`（覆盖 Radium 区块存储 Mixin）、`gpumemleakfix`（与 GPUTape 重复注入 `RenderTargetMixin`）、`memoryleakfix`（与 ModernFix/AllTheLeaks 冗余）、`recipeessentials`（与 ModernFix 重定向冲突）、`RuOK Pre-Release`（与 Embeddium/EntityCulling/ImmediatelyFast/Flerovium 重叠）。
- **深度配置调优**：修复 `chunksending.json` 语法错误导致启动 NPE；调优 `SmoothBoot` / `Embeddium` / `Flywheel` 线程数防抢核掉帧；开启 `ServerCore` 实体激活范围与常加载优化；调优 `Sound Physics Remastered` 声学射线数；限制 `Oculus` 阴影距离为 `6` 区块；关闭垂直同步与同步区块写入。
- **实机验证通过**：在 460 MB 复杂机械动力 + TaCZ 存档中实机进图运行，开启严格 OpenGL 校验（`use_no_error_g_l_context: false`），**0 崩溃、0 OpenGL 报错、0 Mixin 冲突、0 区块泄漏、0 服务器掉 TPS**（GTX 1650 4GB @ 1080p 启用极速优化版 Body Camera 光影实测显存仅占 `1413 / 4096 MiB`，GPU 占用 `30%–41%`）。
