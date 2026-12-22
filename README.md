# Etcc 1.20.1 Forge 深度光影性能优化整合包 (`v1.0.0`)

> **Minecraft 版本**：`1.20.1` ｜ **加载器**：`Forge 47.4.23` ｜ **Java 要求**：`Java 17` 或 `Java 21`（推荐 Java 21 + 分代 ZGC）  
> **打包格式**：标准 **MCBBS (`mcbbs.packmeta`) + CurseForge (`manifest.json`) 双兼容整合包**，支持 **PCL2 / HMCL / Prism / BakaXL / FCL** 一键拖拽导入！

---

## 一、快速下载整合包（`416.52 MB`，全部节点均已实测支持 `HTTP 206` 多线程断点续传）

> **提速技巧**：以下国内节点**全部支持多线程分片下载**。复制任意一条链接粘贴到 **Neat Download Manager (NDM) / IDM / Motrix / Aria2 / 迅雷** 中开启 8~16 线程下载，可轻松跑满家用宽带！

| 优先级 | 线路节点 | 适用地区/特点 | 一键直链下载 |
| :--- | :--- | :--- | :--- |
| **首选 1** | **Xget 加速节点** | 实测单线程速度最快、支持 206 多线程 | [点击下载 (xget.xi-xu.me)](https://xget.xi-xu.me/gh/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **首选 2** | **GH-Proxy 主线** | 实测稳定高速、直连免验证 | [点击下载 (gh-proxy.com)](https://gh-proxy.com/https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **首选 3** | **GH-Proxy CDN** | 全球 CDN 节点、电信/联通友好 | [点击下载 (cdn.gh-proxy.com)](https://cdn.gh-proxy.com/https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **备用 4** | **GitHubProxy.cc** | 低延迟备用节点 | [点击下载 (githubproxy.cc)](https://githubproxy.cc/https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **备用 5** | **腾讯 EdgeOne 节点** | 国内三大运营商优选（移动/教育网推荐试这条） | [点击下载 (edgeone.gh-proxy.com)](https://edgeone.gh-proxy.com/https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **备用 6** | **香港节点** | 香港直连线路 | [点击下载 (hk.gh-proxy.com)](https://hk.gh-proxy.com/https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **备用 7** | **GH-Proxy.org** | 备用主域 | [点击下载 (gh-proxy.org)](https://gh-proxy.org/https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |
| **原链** | **GitHub 官方源** | 已有代理或开启 Watt Toolkit (Steam++) 时推荐 | [点击下载 (github.com)](https://github.com/YGGOXX/Etcc-Modpack-1.20.1/releases/download/v1.0.0/Etcc-1.20.1-Forge-Optimized-v1.0.0.zip) |

### 下载后校验（可选，防断流损坏）
```text
SHA-256: 5A89B8391C0A14E0A9629C8A14E26B24CDBA8C26D82F01AF185E6A829B94C2BE
文件大小: 436,753,921 字节 (416.52 MB)
```
Windows PowerShell 校验命令：
```powershell
Get-FileHash .\Etcc-1.20.1-Forge-Optimized-v1.0.0.zip -Algorithm SHA256
```

### 其他国内零成本高速方案（如果未来公益节点波动）
1. **Watt Toolkit (Steam++)**（免费开源）：开启「GitHub 加速」后直接点上方 **GitHub 官方源** 原链即可满速下载。
2. **免费自建专属加速**：在 Cloudflare Workers 免费部署 `hunshcn/gh-proxy` 或 `xixu-me/Xget`（每天 10 万次免费请求，无单文件体积上限，不限速）。

---

## 二、一键安装教程（PCL2 / HMCL，零门槛）

1. 从上方任意线路下载 `Etcc-1.20.1-Forge-Optimized-v1.0.0.zip`（**不要解压**）。
2. 打开 **PCL2** 或 **HMCL** 启动器，把 `.zip` 文件**直接拖进启动器主界面**。
3. 输入版本名（例如 `Etcc`），点击确认安装：
   - 启动器会自动从国内 **BMCLAPI** 镜像高速补全原版 `1.20.1` 与 `Forge 47.4.23`（约 5~10 秒）；
   - 自动部署全部 **84 个模组**、**TaCZ 枪包**、**3 套光影包** 与已调优配置。
4. **内存分配建议**：
   - **16 GB 物理内存**：分配 **6 GB ~ 8 GB**（`6144M` ~ `8192M`）；
   - **32 GB 物理内存**：分配 **8 GB**（请勿分配 12GB+，避免挤占系统内存与显存共享）。

### 进阶：Java 21 玩家推荐参数（大幅提升 1% Low 稳帧）
整合包默认内置兼容 **Java 17 & Java 21** 的低停顿 G1GC 参数，开箱即用。如果你的启动器选用了 **Java 21**（如 Microsoft OpenJDK 21 / Temurin 21 / Zulu 21），强烈建议在「版本设置 → 高级启动选项 → JVM 参数」替换为分代 ZGC：

```text
-Xms4096m -XX:SoftMaxHeapSize=6144m -XX:+UseZGC -XX:+ZGenerational -XX:+DisableExplicitGC -XX:ConcGCThreads=3 -XX:ParallelGCThreads=6 -XX:+UseStringDeduplication -XX:+ZUncommit -XX:ZUncommitDelay=300
```

---

## 三、内置光影说明（默认已开启极速优化版）

| 光影包 | 特点与适用场景 |
| :--- | :--- |
| **`Body Camera Shader - V1.6.0-极速优化版.zip`**（默认启用） | 保留原版执法记录仪观感，修复 `composite4` 未受控 81-tap 泛光死循环与 `shaders.properties` 失效 Pass，增加阴影距离/受光面早退、4-tap 旋转 PCF 与 4:3 黑边早退，帧率大幅跃升且显存/GPU 压力大减 |
| **`Body Camera Shader - V1.6.0-简体中文内嵌版.zip`** | 原版完整保留，可随时在光影菜单切换对比 |
| **`MakeUp-UltraFast-9.5d.zip`** | 轻量级写实光影（已预配极速档），适合核显或入门独显追求更高帧率 |

---

## 四、核心优化与冲突清理摘要

完整改动列表请参阅 [CHANGELOG.md](./CHANGELOG.md)。

- **新增性能模组（Modrinth 官方 1.20.1 Forge）**：`Colorwheel`（Flywheel × Oculus 光影硬件实例化）、`EntityCulling`、`ImmediatelyFast`、`BadOptimizations`、`Clumps`、`spark`；`ModernFix` 更新至 `5.28.14`。
- **移除冲突/冗余模组**：移除 `KryptonReforged`（覆盖 Radium 区块存储 Mixin）、`gpumemleakfix`（与 GPUTape 重复注入 `RenderTargetMixin`）、`memoryleakfix`（与 ModernFix/AllTheLeaks 冗余）、`recipeessentials`（与 ModernFix 重定向冲突）、`RuOK Pre-Release`（与 Embeddium/EntityCulling/ImmediatelyFast/Flerovium 重叠）。
- **深度配置调优**：修复 `chunksending.json` 语法错误导致启动 NPE；调优 `SmoothBoot` / `Embeddium` / `Flywheel` 线程数防抢核；开启 `ServerCore` 实体激活范围与常加载优化；优化 `Sound Physics Remastered` 声学射线数；限制 `Oculus` 阴影距离为 `6` 区块；关闭垂直同步与同步区块写入。
- **实机验证通过**：在 460 MB 复杂机械动力 + TaCZ 存档中实机进图运行，开启严格 OpenGL 调试校验（`use_no_error_g_l_context: false`），**0 崩溃、0 OpenGL 报错、0 Mixin 冲突、0 区块泄漏、0 服务器掉 TPS**（GTX 1650 4GB @ 1080p 启用极速优化版 Body Camera 光影实测显存仅占 `1413 / 4096 MiB`，GPU 负载 `30%–41%`）。
