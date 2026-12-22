# Changelog — Etcc 1.20.1 Forge Optimized

## v1.0.0 (2026-12-22)

### 1. 光影深度性能优化 (`Body Camera Shader - V1.6.0-极速优化版.zip`)
- 修复 `shaders/world0/composite4.fsh`：将未受控的 `9x9`（81 次采样/像素）二维高斯模糊与 `colortex8MipmapEnabled` 包裹进 `#if BLOOM == 1`，避免关闭泛光时每帧浪费近 3 亿次纹理采样。
- 修复 `shaders/shaders.properties`：将 Oculus 不支持的复合布尔表达式改写为标准 `#if ... program.world0/composite1..4.enabled=false #endif`，新增 `#if ENABLE_SHADOW == 0` 跳过无用阴影计算。
- 优化 `shaders/world0/composite.fsh`：修复 `colortex4Format = RGBA2` 报错（按 `AO` 开关切换 `RGB8`/`R8`），将阴影 bias 提至循环外，加入距离/越界/无天空光早退、受光面快速路径与 4-tap 旋转 PCF。
- 优化 `shaders/world0/final.fsh`：4:3 黑边区域早退（直接跳过 25% 像素）、复用中心采样、`gl_FragData[0]` 规范化。
- 修复 `shaders/world0/composite2.fsh` 未初始化 `vec3 extractbright`。
- 调整 `config/oculus.properties`：`maxShadowRenderDistance=6`，默认启用极速优化版光影。

### 2. 模组栈增补与冲突排查（最终保留 84 个活跃模组）
- **新增**：
  - `colorwheel-forge-1.3.3+mc1.20.1.jar`（让 Create 机械动力 Flywheel 渲染管线在 Oculus 光影下走实例化加速，显著减少机械建筑掉帧）
  - `entityculling-forge-1.12.3-mc1.20.1.jar`（异步遮挡剔除不可见实体/方块实体，已将 `tacz:bullet` 与 `tacz:target_minecart` 加入白名单）
  - `ImmediatelyFast-Forge-1.5.6+1.20.4.jar`（HUD/字体/实体批处理渲染加速）
  - `BadOptimizations-3.0.1-1.20.1.jar`（客户端微优化；已关闭 `enable_entity_flag_caching` 避免与 Radium 重叠）
  - `Clumps-forge-1.20.1-12.0.0.4.jar`（合并密集经验球防实体卡顿）
  - `spark-1.10.53-forge.jar`（性能分析工具）
- **更新**：
  - `modernfix-forge-5.27.77` → `modernfix-forge-5.28.14+mc1.20.1.jar`
- **移除冲突/冗余模组**：
  - `KryptonReforged-0.2.3.jar`（Windows 下无原生加速且覆盖 Radium 的 `ThreadedAnvilChunkStorageMixin`）
  - `gpumemleakfix-1.20.1-1.8.jar`（与 `GPUTape` 冲突：重复注入同一 `RenderTargetMixin` 目标）
  - `memoryleakfix-forge-1.17+-1.1.5.jar`（与 `ModernFix` + `AllTheLeaks` 高度冗余）
  - `recipeessentials-1.20.1-4.7.jar`（Mixin 重定向被 ModernFix 覆盖）
  - `ruok-forge_1.20.1_Pre-Release_6-1.7.4.jar`（预发布实验性 Mixin 与 Embeddium/EntityCulling/ImmediatelyFast/Flerovium/ParticleCore 重叠）
- **已知无害原版/内容包日志提示**（非崩溃、不影响游玩）：
  - `REIPluginCompatibilities 12.0.93`（1.20.1 最新版）与 `Create 6.0.8` 较新的 JEI Tooltip API 存在部分适配提示，REI 仍可正常完成加载与检索。
  - `KhanPowder_v0.9.06.zip` 枪包内原有 2 个损坏枪械条目（`murasamet:chinalake`、`murasamet:m1carbin`），原样保留未改动枪包内容。

### 3. 全链路配置调优
- `config/chunksending.json`：修复原配置 `"enabled:": true` 多余冒号导致的启动 NPE。
- `config/smoothboot.json`、`config/embeddium-options.json`、`config/flywheel-client.toml`：合理限制后台工作线程数（`main: 6`、`chunk_builder_threads: 4`、`workerThreads = 4`），防止多核争抢拖垮主线程睿频与 1% Low。
- `config/sound_physics_remastered/soundphysics.properties`：将声学射线从 `32×4`（512 格）调优至 `12×2`（96 格）并启用严格遮挡，显著减轻枪战音频 CPU 尖刺。
- `config/servercore/`：开启 `disable-spawn-chunks`、`lobotomize-villagers`、`activation-range`（已豁免 `minecraft:arrow`、`minecraft:item`、`tacz:bullet`、`create:*contraption`）及快速群系查找。
- `config/modernfix-mixins.properties`：启用 `dynamic_resources`、`remove_spawn_chunks`、`skip_redundant_saves`。
- `config/tacz-client.toml`、`config/create-client.toml`、`config/particle_core_config.toml`、`config/entity_model_features.json`、`config/betterfpsdist.json`、`config/cull-less-leaves.json`、`options.txt`：全面降低粒子/模型 LOD/渲染冗余开销，关闭垂直同步与同步区块写入。

### 4. 实机进图验证结果
- 测试环境：Xeon E5-2698B v3 + GTX 1650 4GB + Microsoft OpenJDK 21.0.7 + 460 MB 复杂单人存档，开启严格 OpenGL 调试校验（`use_no_error_g_l_context: false`）。
- 验证结论：完整进入世界、渲染并正常退出保存；**0 崩溃报告、0 OpenGL 错误、0 Mixin 冲突、0 区块泄漏、0 `Can't keep up!` 服务器卡顿**；1080p 启用极速优化版 Body Camera 光影实测显存仅占用 `1413 / 4096 MiB`，GPU 负载 `30%–41%`，功耗 `18–27W`。
