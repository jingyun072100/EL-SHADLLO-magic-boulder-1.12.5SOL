[README-Sol.md](https://github.com/user-attachments/files/36854807/README-Sol.md)
# Magic Boulder（Sol 版）

将 KSP 0.17 的彩蛋天体 **Magic Boulder** 以 Kopernicus 天体的形式带回 KSP 1.12.5，并放入 **Sol 行星包**中：它绕 Sol 的 **Moon** 运行，拥有基于 0.17 魔石重建的外观、原版风格的尘埃尾/离子尾/彗发，以及绿色裂纹。

> An unofficial fan restoration of the KSP 0.17 Magic Boulder for KSP 1.12.5 + Kopernicus + Sol. It orbits Sol's Moon and adds stock-style comet dust/ion tails and a coma at 0.25× stock size, with no self-glow/emissive shader.

本项目是非官方粉丝复刻项目，与 Squad / Private Division / Take-Two Interactive 无关，也不是 Sol 行星包的官方组成部分。

## 这个 MOD 做了什么

- 通过 Kopernicus 在 **Moon** 周围注册新的可选择天体 `MagicBoulder`（显示名 `Magic Boulder`）。
- 使用从 KSP 0.17.1 提取的 Magic Boulder 模型和贴图，重建为近距 PQS 地形与远距 ScaledVersion：
  - 近距形状：`magicboulder_height.png`，由 0.17 `boulder` 网格投影、平滑并超分得到。
  - 颜色：`magicboulder_baked_color.png`，2048×1024，暗色岩石 + 高对比度绿色裂纹。
  - 远距法线：`magicboulder_normal.png`。
  - 高度图/颜色图左右边缘做了周期融合，用于消除经度接缝。
  - 地图/轨道图标：`PluginData/MagicBoulder_Icon.png`。
- 恢复 0.17 魔石的 80° 倾角，但按 Sol 版本的设定把轨道放在 **Moon 周围 325 km**：
  - 半长轴 2,063,000 m，偏心率 0，倾角 80°。
  - 升交点经度、近拱点幅角、历元平近点角、历元均为 0。
- 1.7.0 添加彗尾效果：`Plugins/MagicBoulderCometTail.dll` 复用 KSP 原版彗星的尘埃尾、离子尾和彗发（coma）预制体，显示尺寸为原版 `CometVessel` 初始 VFX 尺寸的 **0.25 倍**，保留原版粒子颜色、透明度和发光强度。
  - 彗发球体固定在魔石中心，使彗尾头部包住魔石。
  - 近景（飞行视图，且当前飞船距魔石小于 `nearDistance`）挂在魔石近景 PQS 根节点上；远景或地图视图挂在 ScaledSpace 上。
  - 彗尾朝向由 KSP 的原版逻辑改为“背离太阳”，与真正的彗星尾巴方向一致。
- 本版**没有**自发光/荧光效果：`emissivity = 0`，没有自发光贴图，也没有 `MagicBoulderGlow.dll`。绿色裂纹使用普通受光材质，阴影中不会自行发亮。
- 不修改 `GameData/Kopernicus` 或 `GameData/Sol-Configs` 中的原文件；所有内容都是本 MOD 目录内的文件和运行时 ModuleManager 补丁。

## 轨道与天体参数

| 项目 | 值 |
|---|---|
| 参考天体 | Moon（Sol） |
| 半长轴 | 2,063,000 m（距 Moon 表面约 325 km） |
| 偏心率 | 0 |
| 倾角 | 80° |
| 升交点经度 | 0° |
| 近拱点幅角 | 0° |
| 历元平近点角 | 0° |
| 历元 | 0 |
| 轨道周期 | 约 2.3356 小时 |
| 圆轨道速度 | 约 1541.60 m/s（由 KSP 按 Moon 引力计算） |
| 天体半径 | 7 m |
| 质量 | 630000 kg（630 t） |
| 引力参数（GM） | 4.2046704E-05 |
| 影响球半径（SOI） | 500 m |
| 自转周期 | 41220 s（11.45 h） |
| 地图最大缩放 | 50 m |
| 时间加速高度限制 | 0 / 100 / 200 / 500 / 1000 / 5000 / 10000 / 50000 m |
| PQS 模板 | 原版 Gilly（仅作为 PQS/材质模板） |

原版 0.17 魔石的 80° 倾角被保留，但**环绕天体从 0.17 的轨道位置改成了 Sol 的 Moon，并改为 325 km 圆轨道**；这是 Sol 版本的设计目标，不是对 0.17 轨道的逐项照搬。

7 m 天体的实际引力可以忽略；500 m 的 SOI 主要是为了让 KSP 在近距把 MagicBoulder 当作 `mainBody` 并加载其近景地形。没有这个正 SOI 时，飞行视图里只会出现图标/轨道线，3D 表面不会正常出现。

## 依赖 MOD

### 必需

| MOD | 本版本验证/测试使用的版本 | 说明 |
|---|---|---|
| Kerbal Space Program | 1.12.5 | 目标版本；其他版本未完整验证 |
| Kopernicus | 1.12.1.256 | **必需**，用于创建 MagicBoulder 天体 |
| Sol 行星包 | 当前 Sol 安装（`Sol-Configs`、`Sol-Textures`、`Sol-Visuals` 等） | **必需**，提供 `Moon` 天体和 `SolSystem` 标记；缺少 Sol 时本 MOD 的配置不会生效 |
| ModuleManager | 4.2.3 | Kopernicus 的依赖；本 MOD 的 `@Kopernicus:NEEDS[SolSystem]` 补丁也依赖它 |
| Harmony（0Harmony） | 2.2.1 | Kopernicus 的依赖 |
| ModularFlightIntegrator | 1.2.10 | Kopernicus 的依赖 |
| KSPTextureLoader | 1.0.44 | Kopernicus 的依赖 |

### 强烈推荐（地形性能）

| MOD | 本版本验证/测试使用的版本 | 说明 |
|---|---|---|
| KSPBurst | 1.7.4.11 | 为 BurstPQS 提供运行时依赖 |
| BurstPQS | 1.0.33 | 为 Kopernicus 的近距 PQS 地形提供批处理。缺失时天体仍可加载，但靠近时帧数可能明显下降 |

### 不是本 MOD 的前置

Sol 的其他可选视觉/兼容 MOD（例如 Parallax、Scatterer、EVE、FAR、ReAtmo、Deferred、KSPCommunityFixes 等）不是 MagicBoulder 的必需依赖。它们可能影响 Sol 的整体画面、性能或本 MOD 的透明粒子观感，但本 MOD 本身不要求安装它们。Sol 自身的完整依赖和要求请以其发布包/安装说明为准。

部分依赖发布页：

- Kopernicus：<https://github.com/Kopernicus/Kopernicus/releases>
- ModuleManager：<https://github.com/sarbian/ModuleManager>
- HarmonyKSP：<https://github.com/KSPModdingLibs/HarmonyKSP/releases>
- KSPTextureLoader：<https://github.com/Phantomical/KSPTextureLoader/releases>
- KSPBurst：<https://github.com/KSPModdingLibs/KSPBurst/releases>
- BurstPQS：<https://github.com/Phantomical/BurstPQS/releases>
- ModularFlightIntegrator：使用 Kopernicus / CKAN 提供的兼容版本

Sol 行星包不包含在本 MOD 中，请按你获取 Sol 的渠道安装；本 MOD 不重新分发 Sol 的任何文件。

## 安装

1. 安装 KSP 1.12.5、Kopernicus、Sol 行星包以及上表中的必需依赖。
2. 删除旧的 `GameData/MagicBoulder`（如果存在），再把本发布包的 `GameData/MagicBoulder` 放入 KSP 的 `GameData` 目录：

   ```
   Kerbal Space Program/
   └─ GameData/
      └─ MagicBoulder/
         ├─ Config/
         ├─ Plugins/
         ├─ PluginData/
         ├─ Textures/
         ├─ MagicBoulder.version
         └─ README.txt
   ```

3. 启动游戏。ModuleManager 会通过 `@Kopernicus:NEEDS[SolSystem]:AFTER[SolSystem]` 追加 MagicBoulder 天体。
4. 在跟踪站查找 `Magic Boulder`，它应该在 Moon 附近；也可以把它设为目标或飞近观察。
5. 如果从 1.5.x 或更早版本升级，请确认旧的 `Plugins/MagicBoulderGlow.dll` 已被删除，并删除 `Plugins` 下已不再使用的旧插件；不要和新版 DLL 混在一起。

## 彗尾配置

彗尾由 `Config/MagicBoulderCometTail.cfg` 控制，修改后需要重启 KSP 或重新进入飞行场景才会重新读取：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `scale` | `0.25` | 相对于原版 `CometVessel` 初始 VFX 尺寸的缩放倍数 |
| `baseComaWidth` | `10000` | 原版彗发的初始 `comaWidth`，乘以 `scale` 使用 |
| `baseTailLength` | `1000000` | 原版彗尾的初始 `tailLength`，乘以 `scale` 使用 |
| `enableDustTail` | `true` | 是否启用尘埃尾 |
| `enableIonTail` | `true` | 是否启用离子尾 |
| `enableComa` | `true` | 是否启用彗发头部球体 |
| `nearDistance` | `100000` | 当前飞船距离魔石小于该值（米）且不在地图视图时使用近景挂载，否则使用远景挂载 |

如果特效过大、过亮、遮挡视角或影响帧数，可以先把 `enableComa`、`enableIonTail`、`enableDustTail` 分别设为 `false` 来定位问题，或调整 `scale` / `nearDistance`。

## 已知问题和注意事项

### 1. 必须同时安装 Kopernicus 和 Sol

本 MOD 是 Kopernicus 天体，并通过 `:NEEDS[SolSystem]` 只在 Sol 环境中启用。缺少 Sol 时配置不会生成 Magic Boulder；缺少 Kopernicus 时也无法创建天体。它不能用在纯原版 KSP 中。

本 MOD 同时定义了名为 `MagicBoulder` 的天体。**不要把它与另一个 Magic Boulder 实现（例如基于原版系统的版本）装在同一套 KSP 里**，否则可能发生同名天体、重复轨道或渲染冲突；请只在 Sol 安装中使用 Sol 版。

### 2. 彗尾是固定尺寸的视觉效果，不随距太阳远近变化

彗尾插件把假彗星的 `vfxRatio` 和 `atmosphereVFXRatio` 固定为 1，并使用固定的 0.25 倍尺寸、原版颜色和透明度。因此：

- 它不是真正的原版彗星（`CometVessel`/`ModuleComet`）：没有彗星资源、没有近距尘埃/间歇泉、没有彗星科学实验，也不受彗星距离太阳的 VFX 曲线控制。
- 无论 MagicBoulder 在轨道上的位置如何，彗尾和彗发都会保持启用；这与原版彗星“靠近太阳时增强、远离时减弱”的行为不同。
- 彗尾是纯视觉对象，不会改变魔石的轨道、质量或碰撞；500 m 的 SOI 也不受彗尾影响。

### 3. 彗尾依赖 KSP 原版彗星预制体

插件在运行时通过反射读取 `CometManager.Instance` 的 `dustTailParticleFarEffect`、`ionTailParticleFarEffect`、`comaNearEffect`，并向原版 `CometVessel`/`CometParticleController`/`SphereVolume` 写入参数。因此：

- 只验证 KSP 1.12.5；如果 KSP 或其他 MOD 移除了原版彗星系统、替换了 `CometManager` 预制体/字段，彗尾可能不出现或报错。
- 如果日志中出现 `[MagicBoulderCometTail] No comet prefab could be attached.`，说明原版彗星预制体没有找到；此时魔石本体仍可能存在，只是没有彗尾。
- 插件使用了反射访问原版内部字段，未来 KSP 更新可能破坏兼容性。

### 4. 近景/远景切换可能出现跳变

彗尾在近景和远景各生成一套实例，并在 `nearDistance`（默认 100 km）处切换。切换时可能观察到一次彗尾/彗发外观跳变，尤其是在地图视图与飞行视图之间切换，或加/减速跨越 100 km 时。可以通过调整 `nearDistance` 或在遇到问题时关闭部分特效来规避。

### 5. 透明粒子和视觉 MOD 可能引起闪烁/亮度异常

Sol 安装通常还会带有 Parallax、Scatterer、EVE、ReAtmo、Deferred 等视觉或渲染相关 MOD。它们不属于本 MOD 的依赖，但可能影响彗尾/彗发的透明排序、亮度、遮挡或帧数。若出现闪片、彗尾被裁切、颜色异常或明显掉帧，建议先关闭彗尾的三个 `enable*` 选项逐一排查，再确认是否与某个渲染 MOD 有关。

### 6. 靠近时帧数可能下降

和 Stock 版一样，缺少 **KSPBurst + BurstPQS** 时，Kopernicus 的批处理地形路径不会启用；7 m 小天体在近距可能出现明显帧数下降。彗尾和彗发本身也会增加粒子/透明渲染开销。即使依赖齐全，实际帧数仍受电脑配置、分辨率、其他 Sol 视觉 MOD 和游戏设置影响，本项目没有在所有配置上做性能保证。

### 7. 目标很小，轨道和着陆不显眼

- 半径 7 m，绕 Moon 的轨道半长轴约 2,063,000 m（约 325 km 高度），倾角 80°。
- SOI 只有 500 m，捕获/交会窗口很窄；它在默认地图缩放下只是一个小点或图标，需要跟踪站图标、目标选择和近距离视角。
- 引力可忽略；靠近时注意碰撞。`maxZoom = 50` 用于允许地图继续放大到能看到 7 m 实体。
- PQS 近景只在接近 SOI/成为 `mainBody` 后完整加载；远距离时主要看到图标、轨道线和很远的缩略体。

### 8. 外观不是 0.17 的逐像素复刻

- 近距地形由 0.17 形状转换出的周期高度图/颜色图重建，远距使用颜色图 + 法线图；轮廓和绿色裂纹接近 0.17，但近看细节不会与原始网格完全一致。
- 没有自发光/荧光效果，也没有把绿色裂纹做成独立发光体；这是 1.5.0 之后的有意设计。
- 贴图分辨率有限；极端近距离可能看到细节不足。
- 高度图和颜色图做了窄边接缝融合，以消除明显经度接缝，但极端角度下仍可能看到轻微纹理接缝。

### 9. 卸载、旧缓存和旧版文件

- 删除 `GameData/MagicBoulder` 即可卸载本 MOD；但和所有 Kopernicus 天体 MOD 一样，**不要在游戏中途或仍在使用该天体的存档中卸载 Kopernicus/Sol/MagicBoulder**，否则存档可能无法正常加载。升级前建议备份 `saves`。
- Kopernicus 生成的 `GameData/MagicBoulder/Cache/MagicBoulder.bin` 位于本 MOD 目录内，不随发布包分发；删除后会在下次启动时重建。
- 如果使用过 1.0.4 及更早的旧版本，请额外删除旧的 `GameData/Kopernicus/Cache/MagicBoulder.bin` 和可能残留的 `mesh.hash`；本版本不再使用它们。
- FAR 的 `GameData/Custom_FARAeroData.cfg` 是 FAR 自动生成的文件，不属于本 MOD；删除本 MOD 后 FAR 会在下次启动时重建它。
- 不要和 1.4.x 或更早版本的 `MagicBoulderGlow.dll` 同时保留；旧 DLL 已不再使用。

### 10. 版本与兼容性

- 本版本目标环境：KSP 1.12.5 + Kopernicus 1.12.1.256 + 当前 Sol 行星包。
- `MagicBoulder.version` 的 `KSP_VERSION_MAX` 为 1.12.5；其他 KSP 版本、其他 Kopernicus 版本或其他行星包组合未完整测试。
- Sol 的行星包版本升级可能改变 `Moon`、`SolSystem`、Gilly 模板或 PQS 行为；升级 Sol/Kopernicus 后请先检查日志中是否有 MagicBoulder 或彗尾相关错误。
- 本 MOD 使用原版 Gilly 作为 Kopernicus 模板。Sol 会把 Gilly 从最终天体列表中移除，但 Kopernicus 的模板查找仍可从原版 prefab 读取，这是本 MOD 能工作的原因之一；未来 Kopernicus 若改变模板查找机制，可能需要调整配置。

### 11. 美术资源和许可证

本 MOD 的 0.17 魔石模型/贴图派生自 KSP 0.17.1 的游戏资源，相关原始素材版权归 Squad / Take-Two Interactive 及其关联方所有。本项目是非官方粉丝复刻，不声称拥有 KSP 原始素材的版权，也不包含 Sol 行星包的文件。

仓库目前未声明开源许可证。如果计划公开分发，请在上传前确认原始 0.17 美术资源和 Sol 相关内容的再分发许可，并补充合适的 `LICENSE` 文件。

## 仓库文件结构

```
README.md                             本说明
GameData/MagicBoulder/
├─ Config/MagicBoulder-Kopernicus.cfg Kopernicus 天体定义
├─ Config/MagicBoulderCometTail.cfg   彗尾/彗发配置
├─ Plugins/MagicBoulderCometTail.dll  原版彗尾复用插件
├─ PluginData/MagicBoulder_Icon.png   地图/轨道图标
├─ Textures/                          近距与远距贴图
├─ MagicBoulder.version               KSP 版本信息
└─ README.txt                         包内说明
```

发布包不包含 `Cache/`。它会在首次加载时由 Kopernicus 自动生成。

## 版本说明

- **1.7.0**：添加原版尘埃尾、离子尾和彗发，尺寸为原版初始 VFX 的 0.25 倍；彗发固定包住魔石头部。
- **1.5.1**：修复高度图/颜色图左右边缘接缝，改为窄带周期融合。
- **1.5.0**：移除荧光/自发光插件与自发光贴图，改为普通受光的高对比度绿色裂纹材质。
- **1.4.x**：曾使用独立 PQS 网格/第二材质实现发光，旧 `MagicBoulderGlow.dll` 已不适用于 1.7.0。

## 致谢

- Squad / Take-Two Interactive：KSP 以及 KSP 0.17 的 Magic Boulder 原始内容。
- Sol 行星包的作者和维护者。
- Kopernicus、ModuleManager、Harmony、ModularFlightIntegrator、KSPTextureLoader、KSPBurst、BurstPQS 的作者和维护者。
- 所有参与测试和反馈的玩家。
