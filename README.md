<!--
SPDX-FileCopyrightText: Copyright 2026 Eden Emulator Project
SPDX-License-Identifier: GPL-3.0-or-later
-->

<p align="center">
  <img src="dist/uwp/Assets/JadyxLogo.png" alt="Jadyx 标志" width="128">
</p>

<h1 align="center">Jadyx</h1>

<p align="center">
  一款基于 Eden、面向<b>开发者模式下 Xbox Series X|S</b>的 Nintendo Switch 模拟器，<br>
  并为本移植项目编写了<b>原生 Direct3D 12 渲染器</b>。<br>
</p>

<p align="center">
  <a href="https://github.com/JulianDr14/jadyx/releases/latest"><b>下载最新版本</b></a> ·
  <a href="docs/xbox/xbox_compatibility.md"><b>兼容性</b></a> ·
  <a href="https://discord.gg/3BhyyXGxpd"><b>Discord 社区</b></a> ·
  <a href="https://github.com/JulianDr14/jadyx/issues/new/choose"><b>报告问题</b></a>
</p>

<p align="center">
  <img src="docs/assets/screens/home.jpg" alt="Xbox Series X|S 上的 Jadyx 主界面" width="900"><br>
  <sub>主界面。图中游戏为虚构占位内容，使用原创美术；未使用任天堂的图片、名称或游戏素材。</sub>
</p>

<p align="center">
  <img src="docs/assets/screens/in-game-menu.png" alt="Xbox Series X|S 上的 Jadyx 游戏内快捷菜单" width="900"><br>
  <sub>游戏内快捷菜单。游玩时按住手柄上的 <b>View + Menu</b> 即可打开。</sub>
</p>

> **Beta 测试版。** 部分游戏已能在主机上进入实际游玩阶段，但目前没有游戏可以保证毫无问题。
> 本项目不含、也永远不会提供密钥、固件或游戏：只能使用你从自己的主机中导出的密钥和固件，以及自己拥有的游戏。请参阅[法律声明](#legal)。

**目录：** [进展](#progress)（[内存瓶颈](#the-memory-wall)）·
[架构](#architecture) · [在主机上运行](#running-it-on-a-console) ·
[构建](#building) · [文档](#documentation) · [致谢](#acknowledgements) ·
[法律声明](#legal) · [许可证](#license)

<a id="progress"></a>
## 项目进展

<a id="games"></a>
### 游戏

以下为 Xbox Series X|S 开发者模式下的游戏兼容性。社区数据只描述测试者自己的体验，不代表游戏可以无 bug 通关。首次编译着色器时仍可能出现卡顿。

| 游戏 | 主机 | 性能 | 依据 |
| --- | --- | --- | --- |
| Mario Kart 8（32 位） | Series X | **比赛中 60 FPS**，稳定 | 内部测试；测量的比赛中没有图形错误 |
| Mario Strikers | Series X | **比赛中 60 FPS**，稳定 | 内部测试，包括必杀技过场动画 |
| Mario Wonder | Series X | **55–60 FPS** | 内部测试；社区也报告 Series S 可达 60 FPS |
| Pokémon Legends: Arceus | Series S | **30 FPS**，据报稳定 | 社区报告，Jadyx 0.3.9.0；偶有掉帧，未报告图形问题 |
| Yoshi’s Crafted World | Series S | **60 FPS**，据报稳定 | 社区报告，Jadyx 0.3.9.0，游戏更新 1.0.1 |
| Persona 4 Golden | Series S | **60 FPS**，据报稳定 | 社区报告，Jadyx 0.3.9.0 |
| New Super Mario Bros. U Deluxe | Series X | **游玩、地图和菜单中均为 60 FPS** | 社区报告，Jadyx 0.3.9.0 |
| Cuphead | Series X | **Boss 战、地图和菜单中为 60 FPS** | 社区报告，Jadyx 0.3.9.0；加载画面会掉帧 |

**[查看更多游戏、报告链接和已知限制 →](docs/xbox/xbox_compatibility.md)**
扩展列表还包括 Melty Blood、Bomb Rush Cyberfunk、OMORI、JoJo’s All-Star Battle R、
Diablo III、Captain Toad、Zelda 以及早期主机测试。社区测试者还[报告已通关 Cuphead 的 DLC](docs/xbox/xbox_compatibility.md#completion-and-remaining-problems)。
[Discord 兼容性讨论区](https://discord.com/channels/1561574819672100994/1561576709772419083)中还有其他报告和复测结果。

### 子系统

| 部分 | 本项目的实现方式 | 说明 |
| --- | --- | --- |
| 渲染器 | 自研 D3D12 后端，以 Eden 的 Vulkan 后端为参考 | 功能级别 11.0、着色器模型 6.4；主机不支持 Agility SDK。由于主机硬件曲面细分器不会输出结果，因此使用计算着色器模拟。参见[渲染器内部](#inside-the-renderer) |
| 图像输出 | 使用 FSR 1 放大到电视分辨率，或在 1080p 下进行帧生成 | 帧生成根据已呈现图像插入中间帧，因此 20 fps 的游戏看起来约为 30 fps。参见[图形设置](#graphics-settings) |
| Guest 着色器 | Eden 重编译器生成 SPIR-V，Mesa 的 `spirv_to_dxil` 将其转换为 DXIL，`dxil.dll` 对其签名 | 按游戏缓存到磁盘，并在启动时并行重建；整数纹理会转换为 texel fetch |
| Pipeline | Pipeline 保留其 DXIL；PSO 在首次绘制时构建，闲置后释放 | 最近会话的 pipeline 会在启动时构建（`d3d12_hot.bin`）；多个 pipeline 共享每个阶段的一份绑定数据 |
| 条件渲染 | 在 GPU 上通过 `SetPredication` 进行判断 | GPU 线程不再每帧等待查询结果 |
| CPU | Dynarmic JIT 在 AppContainer 中使用 W^X，支持 64 位和 32 位游戏 | Xbox 上每个核心的代码缓存上限为 128 MiB（`jit_cache_mib`）；按游戏保存的配置会在启动前编译已知代码，参见 [JIT 预热](#the-jit-warm-up) |
| 模拟核心 | 空闲核心会先短暂自旋（`MWAITX`/`UMWAIT`/`pause`），再进入阻塞等待 | 核心间切换可避开大部分约 40 µs 的操作系统唤醒延迟 |
| Guest 内存 | 通过 `*FromApp` API 预留占位内存，按需提交；fiber 栈按需增长；内存不足时将冷 Guest 内存写入交换文件（Permafrost） | 不使用 fastmem：每次 Guest 内存访问都经过页表。参见 [Permafrost](#permafrost-cold-guest-memory-on-disk) |
| 应用内存 | 内存协调器在 Permafrost、纹理和 JIT 之间分配空闲内存；内存守护机制会在接近 5120 MiB 上限时缩减缓存；账本记录每 MiB 的所有者 | 参见[内存守护机制](#the-memory-guard)和[内存瓶颈](#the-memory-wall) |
| 纹理 | 在 GPU 上将 ASTC 解码为 BC3；无 alpha 时可用 BC1；白色或黑色背景上的 alpha 遮罩可用 BC4；包含数组纹理 | `astc=bc3` 保留 CPU 路径；`astc_opaque=bc3` 将所有 ASTC 纹理保留为 BC3；`astc_arrays=rgba` 将数组纹理保留为 RGBA8；`astc_mip0=drop` 丢弃大型多 mip ASTC 纹理的顶层（节省四分之一内存，但细节减半） |
| 音频 | XAudio2 2.9 | PC 和 Series 使用相同路径 |
| 前端 | 首页、游戏库和设置页；游戏库支持磁盘封面缓存、筛选、游玩时间和置顶游戏；按住 View + Menu 可打开全屏游戏内菜单，含截图和图形选项 | 界面支持英语、西班牙语和巴西葡萄牙语；游戏、密钥、固件、更新、DLC 和存档可通过 [Jadyx Portal](#jadyx-portal) 从 PC 或手机传送，也可从文件夹、ZIP 或 USB 导入。参见[前端](#the-front-end) |
| 游戏选项 | 在游戏库中为每款游戏提供 Mods、Cheats、Updates、DLC、Graphics 和 Pulse | 游玩时也可在游戏内菜单中更改 Cheats 和部分图形选项。参见[游戏选项](#game-options) |
| Mods | 按优先级安装；可从 GameBanana 或 CNX 索引浏览和下载，也可从本地压缩包安装 | 支持 `.zip`、`.7z` 和 `.rar`；压缩包含多个变体时可选择安装项。参见 [Mods](#mods) |
| Cheats | 从游戏文件和在线 nx-cheats-db 加载 Atmosphere 金手指，可在启动前或游玩时启用 | 参见 [Cheats](#cheats) |
| 更新和 DLC | 从 NSP 或 XCI 导入并验证，存放在内部存储或直接从 USB 读取；也可通过 Jadyx Portal 传送 | 可保留多个更新版本，但同一时间仅启用一个。参见[更新和 DLC](#updates-and-dlc) |
| 应用更新 | Jadyx 自动发现新版本、下载并验证；Series 上通过手机或 PC 的 Device Portal 引导安装 | Stable 和 Preview 两个通道；签名清单与 SHA-256 校验；下载支持续传。参见[更新 Jadyx](#updating-jadyx) |
| 输入 | Xbox 手柄；PC 上支持可重新绑定按键的键盘 | 每款游戏可选择模拟手柄类型（Pro、Joy-Cons、掌机）；所选手柄断开时不会静默切换到其他手柄；菜单方向输入支持连发 |
| 恢复 | GPU 故障后返回游戏库，而不是关闭应用 | Series 上仍在验证 |
| 会话（Pulse） | 选择 **返回首页** 可保存正在运行的游戏；再次选择该游戏即可从原处继续 | 64 位和 32 位游戏已在 Series 和 PC 上完成保存与恢复测试。参见 [Pulse：从离开处继续](#pulse-resume-where-you-left-off) |

<a id="the-memory-wall"></a>
### 内存瓶颈

目前测试中内存需求最高的游戏，最能体现本移植项目的限制。它在 Series 上可以正确绘制，但最重的加载场景需要的内存超过应用上限。在 Permafrost 之前，渲染器无法创建缓冲区，游戏会在几分钟内退回游戏库。现在 Permafrost 会把游戏暂时不用的 Guest 内存写入磁盘，游戏可以继续运行；代价是读回这些内存时会掉帧。

**为什么内存不够。** Game 模式下整个应用的内存上限为 5120 MiB，GPU 也共享这部分内存。Switch 分配给游戏约 3.2 GiB，而这款游戏几乎会用完。模拟器还需要自己的空间：JIT、着色器和 pipeline，尤其是每张纹理的第二份副本。游戏纹理先存在模拟内存中，GPU 还需要一份自身格式的纹理副本。PC 上第二份副本位于显卡内存；Series 上则会占用同一个 5120 MiB 上限。

在 PC 上以不限内存的方式测量，以下为 Series 上失败的加载场景：

| 项目 | MiB | 能否缩减？ |
| --- | --- | --- |
| 模拟的 Switch 内存 | 2460 | 不能：这是游戏本身的内存 |
| GPU 纹理 | 加载期间约 1000；不限缓存时最高 2000 | 只能更早淘汰，或降低分辨率 |
| 模拟器自身分配（C++ 堆） | 750 | 部分可以：约 400 MiB 是尚未归因的大块内存 |
| 其他 GPU 内存（上传环、缓冲区） | 460 | 已缩减 |
| JIT 代码缓存 | 300–400 | 现在每核心上限为 128 MiB；上限更低会导致更多重新编译 |
| 可执行文件及其 DLL | 200 | 不能 |

不计纹理，总量约为 4.25 GiB，因此在上限内只剩约 870 MiB 可用于纹理。失败场景同时需要约 1000 MiB 纹理。取消内存上限时，应用峰值约为 6.4 GiB。

**目前已采取的缩减措施：**
- PSO 在 pipeline 绘制时构建、闲置后释放，而不是整个会话都保留（每个约 100 KiB；某款游戏的 17,000 个 pipeline 共约 1.3 GiB）。
- 图形 pipeline 共享从各着色器读取的内容：15,000 多个 pipeline 从 160 MiB 降至 26 MiB。
- JIT 代码缓存每核心上限为 128 MiB，并压缩每个代码块的元数据：链接位置从约 230 字节降至约 40 字节，代码块范围从约 385 字节降至 16–24 字节。
- Fiber 栈先提交 64 KiB，再按需增长，而非一次提交 4 MiB（126 个 fiber 可节省约 500 MiB）。
- ASTC 数组纹理也会重新压缩为 BC3：一个含 121 层的数组从 650 MiB 降至四分之一。
- 纹理描述符表按游戏上限分配，而非每个固定占用 16 MiB。
- 系统字体从每个服务重复加载改为只加载一次。
- 上传环最大为 128 MiB。
- 空闲内存仍有 768 MiB 时就开始淘汰纹理。
- 系统拒绝创建缓冲区或纹理时，会回收内存后重试。
- 无 alpha 的 ASTC 纹理会重新编码为 BC1，体积是 BC3 的一半；该游戏这类纹理较少，因此收益有限。
- 创建纹理堆和 staging buffer 时不再清零；小纹理按 4 KiB 打包；稀疏堆会压缩。
- 冷 Guest 内存写入磁盘（[Permafrost](#permafrost-cold-guest-memory-on-disk)）；内存协调器决定回收顺序，先回收空闲纹理，再回收 Guest 内存。
- 每款游戏可在 **Graphics > Texture quality** 中选择 Memory saver，并设置 **Texture memory limit**，以画质或纹理流送换取内存空间。

**接下来的工作：**
- 找出约 400 MiB 的大块堆内存来自何处，并尝试缩减。
- 减少最重场景中 Permafrost 的内存读回，降低帧耗时。

即使解决内存问题，也不代表性能已达标。Fastmem 会把 Switch 地址空间映射到主机内存，使 JIT 代码只需一条指令就能访问 Guest 内存，但 Series 没有足够内存容纳它。因此模拟 CPU 的每次内存访问都要经过页表；该游戏对 CPU 负载较重，在最复杂场景中仍低于 30 fps。

<a id="architecture"></a>
## 架构

应用由一个 UWP 可执行文件组成。同一安装包也可在 Windows PC 上运行，所有改动都会先在 PC 测试，再移至主机。

```mermaid
flowchart TB
    rom[/"Switch 游戏<br/>.nsp · .xci · .nro"/]

    subgraph front["jadyx · 前端"]
        direction LR
        lib["首页 · 游戏库 · 设置<br/>封面 · USB 与外部文件夹"]
        portal["Jadyx Portal<br/>游戏 · 更新 · DLC · 存档<br/>密钥 · 固件"]
        opts["游戏选项<br/>Mods · Cheats · 更新 · DLC · 图形"]
        menu["游戏内菜单<br/>截图 · 手柄 · 图形"]
        input["手柄 · 键盘<br/>每款游戏可选模拟手柄类型"]
    end

    subgraph core["Eden 核心"]
        direction LR
        cpu["Dynarmic JIT<br/>ARM64/ARM32 → x64，W^X<br/>每核心 128 MiB 缓存"]
        warm["JIT 预热<br/>按游戏保存配置"]
        hle["HLE 内核与服务<br/>文件系统 · NVDEC · 音频<br/>核心先自旋再阻塞等待"]
        gpu["Maxwell GPU<br/>命令处理器"]
        pulse["Pulse<br/>保存并恢复会话"]
    end

    subgraph d3d["renderer_d3d12"]
        direction LR
        caches["缓冲区与纹理缓存<br/>GPU 上 ASTC → BC1/BC3"]
        pipes["Pipeline 缓存<br/>使用时构建 PSO，闲置后释放"]
        pred["条件渲染<br/>GPU predication"]
        tess["曲面细分<br/>通过计算着色器模拟"]
        present["Present 管理器<br/>独立的呈现线程<br/>FSR 1 · 帧生成"]
    end

    subgraph shaders["着色器转换"]
        direction LR
        rec["shader_recompiler"] -- SPIR-V --> s2d["Mesa spirv_to_dxil"] -- DXIL --> sign["dxil.dll 验证器"]
    end

    subgraph mem["内存 · 整个应用共用 5120 MiB"]
        direction LR
        coord["内存协调器<br/>确定回收顺序"]
        frost["Permafrost<br/>冷 Guest 内存写入磁盘"]
        guard["内存守护机制<br/>压力级别"]
        ledger["内存账本<br/>记录各所有者的 MiB"]
    end

    subgraph host["Xbox Series · UWP AppContainer"]
        direction LR
        dx["Direct3D 12"]
        xa["XAudio2 2.9"]
        win["CoreWindow · WinRT 存储与输入"]
    end

    rom --> lib
    lib -. "返回时保存 · 重新选择时恢复" .-> pulse
    front <--> core
    warm -. "启动时编译已知代码" .-> cpu
    gpu --> d3d
    pipes --> shaders
    sign -. "签名后的 DXIL，缓存到磁盘" .-> pipes
    guard -- "淘汰纹理 · 释放 PSO · 缩减上传环" --> d3d
    ledger -. "测量" .-> d3d
    ledger -. "测量" .-> core
    coord --> frost
    coord -- "优先回收纹理" --> d3d
    frost -. "写入磁盘与读回" .-> hle
    portal -. "在存储工作线程中安装" .-> lib
    d3d --> dx
    hle --> xa
    front --> win
```

代码位置：

| 路径 | 内容 |
| --- | --- |
| `src/jadyx/` | 前端：CoreWindow 启动（`app/`）、游戏库及其元数据缓存（`library/`）、游戏内菜单（`game/`）、设置、界面语言（`i18n/locales/`）、手柄与键盘（`input/`）、共享绘制代码与设计 token（`ui/`）、文件导入和外部存储（`storage/`）、`jadyx_diag.txt` |
| `src/jadyx/mods/`、`cheats/`、`content/` | 游戏选项：Mods 管理器及商店、Cheats、更新和 DLC 管理器 |
| `src/jadyx/settings/` | System 和 Graphics 页面、全局图形设置及每款游戏的覆盖配置 |
| `src/jadyx/storage/network_portal*`、`library/portal_library.*`、`library/save_transfer.*` | Jadyx Portal：HTTP 服务器与内嵌网页、可续传上传、Portal 展示的游戏库、存档导入导出 |
| `src/jadyx/updates/` | 应用更新器：版本发布、签名清单、可续传下载、引导式安装 |
| `src/dynarmic/` | JIT、AppContainer 所需的 W^X、预热配置及紧凑代码块元数据 |
| `src/common/` | 本移植添加的共享组件：内存账本、Permafrost（`permafrost.*`）、核心先自旋再阻塞等待、按需增长的 fiber 栈、Pulse 存档格式 |
| `src/core/pulse_*` | Pulse：捕获和恢复 Guest 进程（线程、内存、内核对象）以及各 HLE 服务状态；游戏库中的会话位于 `src/jadyx/pulse_sessions.*` |
| `src/video_core/renderer_d3d12/` | D3D12 渲染器：scheduler、缓冲区和纹理缓存、pipeline、根签名、呈现（参见[渲染器内部](#inside-the-renderer)） |
| `src/shader_recompiler/` | Eden 着色器重编译器，以及 D3D12 配置需要的调整 |
| `tools/xbox/mesa/` | 本项目对 Mesa `spirv_to_dxil` 的扩展（pipeline linking、整数采样） |
| `tools/xbox/` | 构建、打包、本地运行、Mesa 构建和崩溃符号化脚本 |
| `tools/xbox/tests/` | 独立 gate（`run-*.ps1`），测试纯策略与组件：内存守护、Permafrost、PSO 驻留、JIT 预热、帧生成、手柄、游戏库、语言、设置、屏幕键盘、Cheats、Mods、Portal 及其网页、存档、更新器 |
| `tools/xbox/tests/renderer-suite/` | 渲染器回归套件：gate、约 470 个通过完整模拟器运行的 Guest 场景，以及性能循环（[文档](docs/xbox/xbox_renderer_suite.md)） |
| `dist/uwp/` | 应用清单和安装包资源 |

两个运行时 DLL 从安装包根目录加载：`spirv_to_dxil.dll`（由 `tools/xbox/build-spirv-to-dxil.ps1` 从 Mesa 构建）和 `dxil.dll`（来自 Windows SDK）。任一文件缺失时，渲染器会回退到通过 CPU 呈现 Guest framebuffer。

<a id="inside-the-renderer"></a>
### 渲染器内部

`renderer_d3d12` 的结构参考 Eden 的 Vulkan 后端。通用 `TextureCache`、`BufferCache`、`ShaderCache` 和 `FenceManager` 模板，以及 Vulkan 的 `StateTracker` 和 `FixedPipelineState` 均为共享代码；D3D12 部分提供对应运行时实现。每个文件各司其职：

| 区域 | 文件 | 内容 |
| --- | --- | --- |
| 设备与提交 | `d3d12_device`、`d3d12_scheduler`、`d3d12_fence_manager`、`d3d12_query_cache` | 设备、direct queue、命令列表和分配器、GPU tick、延迟释放、Guest fence 与 query |
| 呈现 | `renderer_d3d12`、`d3d12_present_manager`、`d3d12_swapchain`、`d3d12_present_blit`、`d3d12_present_cpu`、`d3d12_overlay`、`d3d12_present_fsr`、`d3d12_fsr_plan` | 将每帧合成为独立帧图像，启用时使用 FSR 1 放大；专用线程将图像复制到 swapchain 并呈现（见下文） |
| 帧生成 | `d3d12_frame_gen`、`d3d12_frame_gen_pacer` | 根据已呈现图像生成运动补偿中间帧，并在呈现线程上进行节奏控制（[文档](docs/xbox/xbox_frame_gen.md)，西班牙语） |
| 绘制 | `d3d12_rasterizer*`、`d3d12_accelerate_dma`、`d3d12_maxwell_to_d3d12`、`d3d12_indirect_buffer`、`d3d12_conditional_rendering` | 绘制状态、清除、DMA、重建为 `ExecuteIndirect` 的间接绘制、GPU predication 条件渲染 |
| 曲面细分 | `d3d12_tess_emulation` | 主机硬件曲面细分器无法生成几何体，因此将细分绘制改为计算流程：顶点着色器捕获输出，Hull 阶段和参考细分器移植版在计算着色器中运行，Domain 着色器则作为顶点着色器绘制 |
| Pipeline | `d3d12_graphics_pipeline`、`d3d12_compute_pipeline`、`d3d12_root_signature`、`d3d12_stage_bindings`、`d3d12_pipeline_residency` | PSO 及其根参数、pipeline 之间共享的阶段绑定、需要保留已构建 PSO 的策略 |
| 着色器 | `d3d12_pipeline_cache`、`d3d12_shader_compiler`、`d3d12_linked_shader_cache` | 在工作线程上将 SPIR-V 转换为 DXIL、按游戏缓存 Guest pipeline、复用已链接着色器 |
| 纹理 | `d3d12_texture_cache`、`d3d12_image_*`、`d3d12_depth_stencil_transfer`、`d3d12_astc_gpu_decoder`、`d3d12_sampler`、`d3d12_framebuffer`、`d3d12_texture_formats` | 图像、视图、上传与下载、复制与 blit、GPU 上的 ASTC 解码 |
| 辅助着色器 | `d3d12_blit_image`、`d3d12_blit_compute` | blit、带掩码清除、depth-stencil 打包、ASTC 解码以及 BC1/BC3 编码 |
| 内存 | `d3d12_buffer_cache`、`d3d12_staging_buffer_pool`、`d3d12_transfer_buffer_pool`、`d3d12_resource_allocator`、`d3d12_heap_packing`、`d3d12_gc_readback`、`d3d12_memory_guard`、`d3d12_cache_policy` | 缓冲区、上传环、复用的 GPU scratch buffer、placed texture heap 及其打包、内存守护与压力级别 |
| 绑定 | `d3d12_descriptor_heap`、`d3d12_barrier_batch`、`d3d12_pipeline_helper`、`d3d12_resource_utils` | Descriptor 环和 sampler heap、批量 barrier、draw 和 dispatch 共用的辅助代码 |
| 诊断 | `diagnostics/` | Draw trace、帧转储、性能报告、pipeline 和 ASTC 检查；不进入热路径 |

**呈现。** GPU 线程将每帧合成到三个自有纹理之一并提交。独立线程（`D3D12Present`）等待 swapchain 的 frame latency waitable object，将帧复制到 back buffer 后呈现，因此 GPU 线程不会等待显示器。两个线程在同一个锁下向同一队列提交：如果 `Present` 与 `ExecuteCommandLists` 在两个线程上竞争，可能导致死锁。若 swapchain 不支持 waitable object，或在 `boot.cfg` 中设置 `async_present=0`，呈现就会像以前一样在 GPU 线程上运行。

没有空闲帧时，GPU 线程会复用最旧的、尚未复制的排队帧，而不是等待；Guest 的 vsync 也不再等待迟到的合成结果。pipeline 构建等待有每帧预算。这些机制共同避免一个迟到帧就让目标 30 fps 的游戏跌到 20 fps（[帧链路](docs/xbox/xbox_frame_chain.md)，西班牙语）。

<a id="the-jit-warm-up"></a>
### JIT 预热

**问题。** Dynarmic 会在每个代码块首次运行时，将 Switch ARM64 代码转换为 x64。在 PC 上，这种开销不太明显；但在 Xbox 沙盒中，每次编译还必须切换代码页的可写与可执行状态（AppContainer 强制要求 W^X），而主机 CPU 核心速度更慢。因此，游戏开始的前几分钟以及每个新区域都会出现与 GPU 无关的小卡顿。

**本 fork 的做法。** 记录游戏实际运行的代码，并在游戏启动前完成编译：

1. 游玩时，每个模拟 CPU 核心都会记录编译过的代码块：Guest 地址、长度和 ARM64 指令哈希。不保存主机机器码。
2. 退出时，列表按游戏、核心和可执行文件版本保存（`LocalState\jadyx\cache\jit-profile\<title-id>\core-N.bin`）。先写入临时文件，再重命名，避免崩溃留下半个配置。
3. 下次启动 Guest 之前，各核心使用自己的 JIT 和代码输出预算并行重放配置；加载画面会显示进度。预算按游戏调整：默认每核心 64 MiB，随后可降至 32 和 16 MiB。如果某次会话空闲内存低于 256 MiB，下次预算降低一级；长时间会话始终保有 1 GiB 空闲内存时，则会提高一级。完整配置曾在一款游戏中占用 115 MiB/核心，也就是 1 GiB。
4. 学习会在游玩时继续进行，每次会话都会补充上一次遗漏的内容。

**安全性。** 配置仅是提示。根据配置编译代码块前，必须确认它位于游戏加载的可执行且不可写内存中，并且指令与保存的哈希和长度一致。其他游戏、其他游戏更新版本或其他核心的配置，以及校验和错误的配置都会被丢弃，核心会重新学习。检查未通过的代码块会在游戏运行到那里时照常编译。W^X 和修改代码时的常规失效机制保持不变；预热不会运行 Guest 代码，也不会修改 Guest 状态。

**效果。** PC 上的预加载时间约缩短一半。此功能默认开启；在 `boot.cfg` 中设置 `jit_prewarm=0` 可关闭，设置 `jit_prewarm=record` 则只学习、不预热。

与之相比，Ryujinx 的 PPTC 会将转换后的主机代码缓存到磁盘；本项目的配置只保存“要编译什么”，每次启动仍会重新编译。代价是启动时间，但不会从磁盘读取任何可执行代码。

<a id="the-memory-guard"></a>
### 内存守护机制

**问题。** Game 模式下整个应用的内存上限为 5120 MiB，Series 上 GPU 也共享这部分内存。超过上限后，系统会拒绝新的提交（`CreateCommittedResource` 返回 `E_OUTOFMEMORY`）。应用超过上限后还可能在两秒内被挂起。PC 模拟器通常假定只要还有内存就能继续扩展缓存；固定缓存大小也不可行，因为 2D 游戏能用的内存，对开放世界游戏可能远远不够。

**本 fork 的做法。** GPU 线程每帧测量两项数据：应用相对上限的已提交内存（`Windows.System.MemoryManager.AppMemoryUsage`，与系统 Resource Manager 执行限制时使用的数值相同），以及 GPU 相对 DXGI 预算的用量。两者各自维护压力级别，并取较严重的一项，让所有可选内存使用者据此调整：

| 应用可用内存 | 级别 | 回收策略 |
| --- | --- | --- |
| 大于 768 MiB | 正常 | 不采取措施；纹理按常规速度淘汰 |
| 768 MiB 或以下 | 压力 | 更频繁地运行纹理垃圾回收，并在每帧淘汰更多纹理 |
| 384 MiB 或以下 | 严重 | 额外执行一次更深度的淘汰 |
| 192 MiB 或以下 | 紧急 | 最大力度淘汰 |
| 128 MiB 或以下 | — | 释放已退役的上传缓冲区；清空已链接着色器缓存 |
| 64 MiB 或以下 | — | 上传环缩减到 64 MiB；不再限制淘汰速率 |
| 32 MiB 或以下 | 最后手段 | 排空 GPU，上传环降至 32 MiB 下限 |

已编译的 PSO 也遵循相同压力策略。空闲三分钟的 PSO 会被释放；再次绘制时可用保留的 DXIL 重建。接近各阈值时，闲置十秒就会释放；紧急状态下则只需闲置一秒。

这些级别会较早触发，因为加载画面可能在十秒内增加 500 MiB 的纹理、缓冲区和模拟内存。

GPU 预算还有独立阈值：达到预算的 80%、90% 和 97% 时逐步提高压力级别。

两次测量之间也会检查分配。每个新上传或读回缓冲区都会从上次测得的可用内存估算值中扣除；估值接近 64 MiB 预留空间时会重新测量。如果缓冲区会突破预留值，守护机制会先回收内存：释放已退役缓冲区，等待已提交给 GPU 的工作完成，并复用释放的缓冲区，而不是再创建一个。如果系统仍拒绝提交（例如 staging buffer 或纹理），则再次回收并重试一次。

**设计原则：**
- **滞回。** 进入和退出每个级别使用不同阈值（例如，空闲内存降至 192 MiB 时进入紧急状态，回升到 256 MiB 后才退出），避免缓存大小每帧来回变化。
- **正常情况下不发生停顿。** 常规回收不会等待 GPU。接近预留值时，只等待已提交的工作；每个命令列表最多等待一次，而且不会拆分正在录制的绘制。只有最后手段会排空 GPU。
- **不会释放仍在使用的资源。** 仍被已提交 GPU 工作引用的缓冲区，以及模拟器正在等待的 readback，都会保留到 fence 完成为止。
- **逐步恢复。** 上传环从 32 MiB 逐级恢复到 64 和 128 MiB。每次扩容都要求新增容量加 256 MiB 空闲内存，并连续维持 120 帧。若扩容后又缩小，下次扩容所需时间会翻倍，最多两分钟，让接近上限的游戏稳定下来而非反复振荡。空闲内存达到 768 MiB 并持续十秒后，重新启用已链接着色器缓存。上传环分配失败后 120 帧才重试，不会每帧重试。
- **减少上传缓冲区浪费。** 大缓冲区按 2 的幂的十六分之一粒度取整，提交量最多比请求量高不到 12.5%。例如 17 MiB 上传现在分配 18 MiB，以前会分配 32 MiB。
- **纹理缓存不以整个应用上限为目标。** 纹理预算取 DXGI 预算与“应用上限减去 1.5 GiB”两者中较小值，为模拟的 Switch 内存留出空间。
- **独立测试。** 所有阈值和状态转换都在无设备依赖的 `src/video_core/renderer_d3d12/d3d12_memory_guard.h` 中，并由 `tools/xbox/tests/memory-guard.cpp` 检查。

Guest 内存单独处理：启动时预留地址空间，只在游戏实际触碰时提交。因此，即使游戏映射了很大的堆，未写入的区域也不会占用实际内存。

**追踪内存所有者。** 账本（`src/common/memory_ledger.h`）会在大型使用者分配内存时记账：纹理堆、缓冲区、上传环、着色器字节码、pipeline 和已构建的 PSO，以及模拟 DRAM 和 JIT 已提交的代码。诊断心跳会按所有者输出内存用量以及尚未归因的部分。在 `boot.cfg` 中设置 `memory_audit=1` 后，每分钟以及空闲内存低于 150 MiB 时都会记录堆和内存映射。在 PC 上，`boot.cfg` 中的 `memory_limit_mib` 会通过 job object 限制进程，使 PC 测试也能触及与 Series 相同的内存瓶颈。

<a id="permafrost-cold-guest-memory-on-disk"></a>
### Permafrost：将冷 Guest 内存写入磁盘

**问题。** 模拟的 Switch 内存会随着游戏触碰逐步提交，而大型游戏可能触碰数 GiB 后又数分钟不再使用。在 GPU 也共享的 5120 MiB 内存上限内，这些冷内存足以让应用在最重的加载场景中耗尽内存。

**本 fork 的做法。** 内存不足时，Permafrost（`src/common/permafrost.*`）会将游戏暂时不用的 Guest 内存写入交换文件（`LocalState\jadyx\permafrost.bin`），并在游戏再次访问时读回：
- Guest 内存划分为 2 MiB 粒度。Windows 没有 accessed 位，因此探测线程每秒会让每个驻留粒度中的一个随机页变为 no-access；如果触发异常，说明该粒度正在使用。
- 内存不足时，最久未使用的粒度进入观察期。若观察期内仍未被触碰，写入线程便将其写出并取消提交相关页面。只包含零的页面会直接取消提交，不写入磁盘。
- 访问已写入磁盘的粒度时会读回故障页附近的窗口；如果访问地址持续向前移动，读回窗口也会扩大。若粒度刚读回不久就再次被写出，说明它仍然较热：系统会逐次延长其驻留时间，并由预取线程一次读回整个粒度。

**内存协调器**（`src/jadyx/app/memory_coordinator.h`）负责协调 Permafrost、纹理缓存和 JIT 过去相互争抢的空闲内存。Guest 因读回而停顿时，说明游戏正在使用的内存也被淘汰；此时其他使用者先让步：淘汰空闲纹理并缩减空闲池页面。只有停顿持续时才会降低 Permafrost 的保护标记。没有停顿时，纹理可以使用 Permafrost 释放出的空间继续增长。

此功能默认开启；关闭后，当前测试中内存需求最高的游戏约四分钟就会耗尽内存。测试时可在 `boot.cfg` 中设置 `guest_swap=0` 关闭；对应 gate 为 `tools/xbox/tests/run-permafrost.ps1`。

<a id="the-bug-tracker"></a>
### Bug 追踪器

**问题。** 首次运行某款游戏时发现了一系列 bug：约 30 个 pipeline 因整数纹理采样被拒绝、geometry shader 写入 stream、GPU 挂起、nvmap 断言触发，以及影片播放器中止。逐一从 `jadyx_log.txt` 中查找原因很困难：
- 不支持的功能只报告一次，甚至完全不报告（例如不支持的纹理格式）。
- 被丢弃的 draw 没有计数。
- 所有 `UNIMPLEMENTED` 都混在普通日志里。

**本 fork 的做法。** 追踪器会去重并计数这些 bug，并在 `LocalState\jadyx\log\` 下写入两个独立文件：
- `jadyx_graphics_bugs.log`：每个 bug 首次出现时写一行，包含时间、帧、类别、源代码位置和上下文（着色器哈希、格式、HRESULT）；退出时附上计数表。
- `jadyx_graphics_bugs.json`：提供相同摘要供脚本读取。每个 bug 包含命中次数、首次和末次出现的帧、首次消息，以及各细节分类（每种格式、着色器组合或 HRESULT）的计数。

追踪范围包括：
- 渲染器：丢弃的 draw 和 dispatch、被拒绝的 pipeline、着色器重编译与 DXIL 故障、忽略的状态、没有 DXGI 对应项的格式、跳过的复制和 blit、API 调用失败、设备移除，以及 trace 模式中的 NaN/Inf；
- GPU 引擎、nvdrv 和 nvmap；
- Guest panic；
- 模拟器中每个 `UNIMPLEMENTED`、`ASSERT`、`UNREACHABLE` 和日志 stub 的实际源代码位置。

即使 `log_filter` 隐藏了警告，追踪器仍会收到。可在 `boot.cfg` 中设置 `bug_tracker=0` 关闭。要从主机取回文件，可使用 Device Portal 文件浏览器进入 LocalAppData → 对应包 → LocalState → jadyx → log。

**设计原则：**
- **开销接近于零。** 每个调用点拥有自己的静态计数器。重复命中已知 bug 只需几次 relaxed load/store：没有锁指令、函数调用、内存分配，也不会计算消息参数。测得每次命中约 1 ns；关闭追踪器时约 0.3 ns。
- **每个 bug 只格式化一次消息。** 格式化在独立的冷路径函数中完成，消息放入有界 lock-free 队列，不会阻塞。
- **模拟器线程不执行文件 I/O。** 最低优先级的写入线程约每秒追加一次日志；JSON 最多每十秒重写一次，且只有计数改变时才会重写。设备移除、Guest panic 或游戏退出时立即刷新。
- **尽量防止崩溃丢失。** 崩溃处理程序会使用无锁的标准 C stdio 写出队列中尚未处理的行。
- **每个问题只报告一次。** 若追踪点旁的日志已记录相同 bug，追踪器会将其静音，避免重复。
- **独立测试。** `tools/xbox/tests/bug-tracker.cpp` 覆盖去重、并发、队列、分类、端到端文件输出和运行开销。

<a id="the-front-end"></a>
### 前端

游戏库、设置和游戏内菜单通过 Direct2D 绘制，不使用 XAML：游戏库在应用自己的 swapchain 上绘制；游戏内菜单绘制到 CPU 位图，再由渲染器覆盖到暂停的游戏画面上。界面面向隔着房间使用手柄的场景，采用 [Inter](https://rsms.me/inter/) 字体、统一设计 token 和平滑过渡。若某帧绘制失败，只跳过该帧，不会关闭游戏库或游戏。

**首页、游戏库和设置。** 三个标签页，通过肩键切换（键盘上为 Q 和 E）；页眉显示手柄电量、时钟和用户。当前选中游戏的封面会模糊后铺满背景。
- *首页*：展示置顶和最近游玩的游戏。
- *游戏库*：以网格显示所有游戏，可筛选全部、已玩、A–Z、置顶、最近添加或含 Pulse 会话的游戏，也可按游玩时间排序。按 **Y** 置顶，按 **X** 重新扫描文件夹，按 **Menu** 打开[游戏选项](#game-options)。
- *设置*：左侧为 System、Graphics、Controllers and keyboard、Files 等分类，旁边显示模拟器数据卡片。System 页面还提供应用[更新](#updating-jadyx)、游玩时间、多个手柄（玩家 2 至 8）、离线模式和 Pulse 开关。

游戏库以 4K 输出分辨率绘制。在 App 模式下启动时，由于游戏无法获得所需内存，Jadyx 会说明如何在 Dev Home 中切换到 Game 模式。

**游戏内菜单。** 按住 View + Menu 会暂停游戏，并在模糊背景上打开全屏菜单：显示游戏名称和本次会话时长，提供快捷操作（继续、[Cheats](#cheats)、**返回首页**），并提供手柄（样式、按键、死区）、显示（性能统计）和本游戏[图形](#graphics-settings)设置页面。按 **Screenshot** 可将暂停画面保存为 PNG，路径为 `LocalState\jadyx\captures`。

**封面和标题会缓存。** 读取游戏标题和图标需要通过 Eden loader 打开 NSP 或 XCI，之前还要构建 `Core::System`。过去每显示一页游戏就会对每款游戏执行一次。现在每款游戏会在 `LocalCache\library` 中保存一条小型记录（标题、开发者、图标，以及内部存储中文件的大小和日期），并以原子方式写入。浏览封面页只需读取少量小文件；只有首次发现游戏、文件变化，或使用 **Settings > System > Clear library cache** 后才会重新打开游戏文件。后台工作线程按优先级填充缓存：先处理当前可见页和相邻页，再处理已缓存过的标题，最后分批处理剩余游戏；用户切换页面时会立即让出工作。

**界面语言。** 每条可见文本都有一个 ID（`src/jadyx/i18n/localization.h`），每种语言对应 `src/jadyx/i18n/locales/` 中的一个目录文件。目录在编译时构建；缺失、重复或空翻译都会导致构建失败，避免发布未完成的界面。占位符按位置编号（`{0}`），复数遵循各语言的 CLDR 规则；界面语言根据 Windows 首选语言和 BCP 47 回退规则选择（`es-CO` → `es` → English）。目前英语、西班牙语和巴西葡萄牙语已完整；添加语言只需增加一个目录文件，并在 `locales/registry.cpp` 中增加一行（步骤见[前端说明](docs/xbox/xbox_frontend.md)）。

**Settings > System。** 除自动选项外，所有选择均可明确指定；**Automatic** 会跟随主机（或 PC）的语言和地区：
- *用户名*：游戏加载前写入当前用户配置，供游戏显示；最多 10 个字符，与 Switch 一致。
- *模拟器语言*：英语、西班牙语或巴西葡萄牙语。
- *游戏语言*：Switch 支持的 18 种语言。自动模式按地区选择变体（西班牙地区使用西班牙西语，其他地区使用拉美西语；美式或英式英语等）。若游戏不支持所选语言，则依次选择其声明的其他变体、英语或任意可用语言。
- *主机地区*：美洲、欧洲、日本、澳大利亚/新西兰、中国、韩国或台湾/香港。

**为何使用自有屏幕键盘，而不是系统键盘。** Xbox 系统键盘（`InputPane`）依附于获得焦点的文本控件。应用不使用 XAML，因此没有这样的控件；唯一途径是通过 `CoreTextEditContext` 手动实现文本控件。即使如此，Microsoft 文档也说明输入面板等覆盖 UI 在游戏一类全屏应用中不一定完全受支持，`InputPane.TryShow` 也只是尽力显示。Series 上的应用以全屏游戏运行，因此用户名输入框不能依赖一个可能无法显示的系统覆盖层。`text_entry.h` 中的键盘在 Series 和 PC 上行为一致，可用手柄、鼠标或实体键盘操作，并且是有独立测试的纯逻辑类。按键与主机键盘一致：A 输入，X 删除，Y 插入空格，View 为 Shift，Menu 确认，B 取消。

<a id="jadyx-portal"></a>
### Jadyx Portal

Portal 可通过本地网络将游戏和系统文件从 PC 或手机发送到主机，无需 Xbox Device Portal 或 USB 盘。在 Jadyx 中打开 **Settings > File manager > Jadyx Portal > Start portal**，然后在同一网络的浏览器中打开显示的地址（`http://<console-ip>:8080`），选择 **Generate connection code**，再在浏览器中输入 4 位代码。代码有效期为 5 分钟且只能使用一次；每分钟最多允许输错五次。

- **Games**：接收基础游戏（`.nsp`、`.xci` 或 `.nro`），可存入内部存储或 Dev Mode 的 `D:` 存储。每个上传文件在进入游戏库前都会验证；不完整或损坏的文件不会显示为游戏，页面会说明文件是被截断还是已损坏。
- **Library**：显示主机游戏及封面。可为每款游戏发送更新和 DLC（`.nsp` 或 `.xci`）、下载或加载[存档](#saves)，也可删除内容或游戏；删除操作需再次确认。
- **System**：接收密钥（`prod.keys`、`title.keys` 或 `.zip`）和固件（`.zip`、散装 `.nca` 文件或其所在文件夹）。只有确认版本检查结果后才会安装；检查会比较当前和新固件版本、密钥代数，并警告降级及可能无法打开已安装固件的密钥。导入失败时，原密钥和固件会保留。
- **中断后续传**：连接中断、浏览器或应用重启后，重新配对并选择同一文件，即可从最后一个已确认的数据块继续上传。
- **日志**：整个日志目录（包括图形捕获）可打包为一个 `.tar.zst` 文件下载。
- **应用更新**：在 Series 上，浏览器会下载 Jadyx 已验证的软件包，并交给 Xbox Device Portal（参见[更新 Jadyx](#updating-jadyx)）。

服务器只监听本地网络（有线或 Wi-Fi），不会监听互联网；游戏启动或选择 **Stop portal** 后即停止。密钥和固件也可通过 **Settings > File manager** 从 USB 文件夹或 ZIP 导入，并执行相同的版本检查。设计与协议见 [docs/xbox/xbox_network_portal.md](docs/xbox/xbox_network_portal.md)（西班牙语）。

<a id="saves"></a>
#### 存档

Portal 的 **Library** 页面中，每款游戏的 **Save** 标签有两个操作：
- **Download save**：下载当前 Jadyx 用户的游戏存档 `.zip`。
- **Load save**：选择 `.zip`、`.7z` 或 `.rar`，将其中内容安装为游戏存档。它会替换整个存档；旧存档会移至应用数据目录下的 `mods/save-backups`，不会被删除。

压缩包可直接包含存档文件，也可将文件放在一个以游戏 title id 命名的文件夹内。该结构与 PC 上 Eden 或 yuzu 的 **Open save data location** 所显示的一致，下载的存档也可直接重新加载。Ryujinx 的 `bis/user/save/<number>/0` 文件夹同样受支持。会忽略 macOS 和 Windows 遗留文件（`__MACOSX`、`.DS_Store`、`Thumbs.db`）。

任何内容更改前都会检查完整文件列表。如果压缩包存在以下情况，上传会被拒绝；页面会显示原因，并保留当前存档：
- 已损坏、受密码保护或为空；
- 包含不安全路径或 Windows 无法存储的名称；
- 包含游戏文件（`.nsp`、`.xci`、`.nca`、`.nro`）或其他游戏的存档（页面会指出检测到的 title id）；
- 解压后超过 1 GiB 或 8192 个文件。

页面会在上传前检查扩展名、大小和压缩包签名，并显示使用游戏自身 title id 的预期目录结构。

<a id="game-options"></a>
### 游戏选项

在游戏库中选中游戏并按 **Menu** 可打开选项栏，包含 **Mods**、**Cheats**、**Updates**、**DLC**、**Graphics**、**Pulse** 和 **Delete game**。Mods、更新、DLC 和图形设置会在游戏库中更改，并于下次启动游戏时生效；Cheats 和部分图形设置也可在游玩时更改。

<a id="graphics-settings"></a>
### 图形设置

**Settings > Graphics** 为所有游戏设置默认选项；游戏选项中的 **Graphics** 标签可为该游戏单独覆盖。游戏内菜单的 **Graphics** 页面可修改前四项、游戏时钟、纹理内存上限、GPU accuracy 和当前游戏的主机模式。

| 选项 | 可选值 | 作用 |
| --- | --- | --- |
| 图像放大 | Bilinear、FSR 1 sharp、balanced 或 soft | 使用 FSR 1 将图像放大至电视分辨率，最高 4K；启用后关闭帧生成 |
| 帧生成 | 关闭或开启（自动） | 根据已呈现图像在 1080p 下生成中间帧：20 fps 的游戏看起来约为 30 fps，30 fps 的游戏看起来约为 60 fps；启用后关闭 FSR（[文档](docs/xbox/xbox_frame_gen.md)，西班牙语） |
| 新着色器 | Skip（全部跳过）、Balanced、Wait | pipeline 构建期间 draw 的处理方式：跳过；除全屏 pass 或目标首次绘制外均跳过；或等待。默认值为 Balanced |
| GPU Fence | Immediate、Safe、Wait、Balanced、Accurate | 游戏获知 GPU 完成工作的时机。Immediate 最快；其他选项更精确，但可能降低帧率 |
| GPU command thread | 开启或关闭 | 在独立线程上记录 GPU 命令。关闭可能降低帧率 |

每款游戏还有自己的高级选项：90% 游戏时钟（适用于在 20 和 30 fps 间跳变的游戏）、各向异性过滤、纹理质量（Memory saver 或 Full）、纹理内存上限、GPU accuracy、着色器构建线程数量，以及 Docked 或 Handheld 模式。Handheld 会降低许多游戏的分辨率以节省内存。所有选项都可一键重置。

帧生成不使用 FSR 3 或游戏运动向量：FSR 3 需要主机不提供的 typed UAV load 和 window swapchain；模拟器也无法取得游戏运动向量。FSR 2 和 3 放大同样需要深度和运动向量，FSR 4 则需要更新的 AMD GPU，因此本项目使用 FSR 1 放大（[文档](docs/xbox/xbox_fsr.md)，西班牙语）。

<a id="mods"></a>
### Mods

Mods 页面有三个标签：
- **Installed**：按优先级显示已安装的 Mods。按 **A** 启用或禁用；按 **X** 选中并移动（优先级较高者会覆盖两者共同修改的文件）；按 **Y** 查看文件、更新、移动或卸载。
- **Explore**：以图片网格浏览 [GameBanana](https://gamebanana.com/) 上的游戏 Mods，或 CNX 索引中的玩家翻译和修改。Mod 页面显示图片、说明和文件；按 **A** 下载。可搜索、分类和排序；除非启用显示选项，否则成人评级 Mod 会隐藏。系统根据游戏名称匹配 GameBanana 项目，也可手动更改匹配。
- **Files**：显示你授予应用访问权限的文件夹中的 `.zip`、`.7z` 和 `.rar` 文件，优先使用内部存储。压缩包包含多个 Mod（变体）时，可勾选要安装的项。

Mods 会安装到 Eden loader 读取的位置（`load/<title id>/<mod>`），因此与其他 Eden 版本中的 Mod 一样有效。安装时先解压到 staging 文件夹，再将完整文件夹重命名到目标位置；卸载时先重命名移出，再删除。即使发生崩溃，游戏也不会以半个 Mod 启动。浏览时下载可在后台继续；页面会显示已安装 Mod 是否有新版本。Mods 的版权归其作者所有。

<a id="updates-and-dlc"></a>
### 更新和 DLC

**Updates** 和 **DLC** 可从完整 NSP 或 XCI、USB 盘或文件夹导入，也可通过 [Jadyx Portal](#jadyx-portal) 发送。替换任何内容前都会检查：是否属于当前游戏、密钥能否读取、内容和大小是否完整，以及（可选）整体完整性。可选择复制到内部存储，或不复制、直接从原 USB 盘或文件夹读取。可保留多个更新版本，但一次只能启用一个；DLC 可单独启用或禁用。若启动时找不到 USB 内容，应用会询问是否重新连接，或仅本次不使用该内容启动。移除内容不会影响基础游戏或存档。

<a id="cheats"></a>
### Cheats

在游戏内菜单中更改 Cheats 后，只要恢复游戏就会立即生效，无需重启；即使启动游戏时未启用 Cheats 也一样。

- **来源。** 游戏自己的 Cheat 文件夹（`load/<title id>/<mod>/cheats/<build id>.txt`，与 Atmosphere 格式相同）以及 sthetix 维护的 [nx-cheats-db](https://github.com/sthetix/nx-cheats-db)，该社区数据库会每日更新。每次只下载当前游戏的文件（几 KB），通过 ETag 重新验证；文件未变化时只会收到无响应正文的 304，并在 10 分钟内不再请求。离线时使用上次缓存。Gameplay 和 Graphics（60 FPS、分辨率）Cheats 位于不同标签。Cheats 版权归其作者所有。
- **自动匹配游戏版本。** Cheat 文件对应游戏的特定 build。游戏库读取标题时会取得主模块的 build id（若更新文件中带有该信息，也会读取），并缓存起来，因此页面会自动显示匹配版本的 Cheats。
- **Atmosphere 格式。** 已启用的 Cheats 存在 `toggles.txt` 中，与 Atmosphere 和 EdiZon 一致，因此 Cheat 文件夹可在本应用、Switch 和其他模拟器之间复制。
- **不会静默丢弃整份文件。** 过去 Eden 会在第一行错误处丢弃整个 Cheat 文件，并在 Windows 上重复读取每个文件两次；现在只跳过损坏的 Cheat，每个文件只读取一次。Cheat VM 最多容纳 1024 个 word：页面会显示已使用数量，并拒绝放入后会超出容量的 Cheat，避免 VM 静默地完全不运行。
- **未启用时没有开销。** 未启用任何 Cheat 的游戏不会运行 Cheat 引擎；游戏内菜单的 surface 也只在菜单打开时存在。

<a id="pulse-resume-where-you-left-off"></a>
### Pulse：从离开处继续

在游戏内菜单中选择 **返回首页** 会保存整个会话：游戏内存、线程以及它正在使用的各项服务状态。再次选择该游戏即可从保存时刻继续，而不是从头启动。游戏库会用“Pulse · 日期”标记已保存会话的游戏。

- **保存内容。** Guest 进程（内存、带寄存器状态的线程、内核对象和等待状态）以及游戏所用各项 HLE 服务的状态：GPU 地址空间与 syncpoint、音频 renderer、控制器、applet、文件系统、时间、账户等。不会保存主机缓存（着色器、pipeline、纹理和 JIT 代码），恢复后会重新构建。保存前会将 GPU 写入的内容复制回游戏内存。
- **无法保存时的处理。** 若游戏正处于无法保存的操作中（系统调用、GPU 命令、打开的 applet 或 socket），系统会重试数秒。没有序列化器的服务会明确拒绝；游戏库会显示原因，随后游戏退出且不创建会话。不会影响普通游戏存档。
- **当前状态。** 商业游戏的 64 位和 32 位版本已在 Series 和 PC 上完成保存与恢复；PC 上 2 GiB 内存的游戏约 10 秒可恢复。Homebrew 已在 Series 上通过 100 次保存与恢复循环。
- **限制。** 游戏运行中被强制关闭时不会留下会话：只有“返回首页”完成后才有保存保证。会话可跨应用更新使用：只要 Pulse major.minor 版本相同，就可在不同构建版本中恢复；只有 Pulse 格式改变才会丢弃。会话位于 `LocalState\jadyx\pulse\sessions`，配额为 20 GiB；可在 **Settings > System > Pulse sessions** 中关闭，也可从单款游戏的选项中删除。
- **独立日志。** `LocalState\jadyx\log\jadyx_pulse.txt` 记录每次保存、恢复和拒绝，以及恢复后最初 30 秒内显示的帧数。

设计、阶段和证据见 [docs/xbox/xbox_pulse.md](docs/xbox/xbox_pulse.md)（西班牙语）。

<a id="running-it-on-a-console"></a>
## 在主机上运行

需要：处于开发者模式的 Xbox Series X|S、[最新版本](https://github.com/JulianDr14/jadyx/releases/latest)中的安装包（也可自行[构建](#building)），以及从你自己的 Switch 导出的密钥、固件和游戏。

1. 从发布页下载 **`Jadyx_<version>_x64.appx`** 和 **`Microsoft.VCLibs.x64.14.00.appx`**。在浏览器中打开 `https://<console-ip>:11443`（Dev Home 会显示主机地址），选择 **Add**，选中 appx；若尚未安装兼容版本，则将 VCLibs 作为依赖添加。从 Jadyx 0.3.9.0 起，无需单独上传 `.cer`。
2. 在 Dev Home 中选择 Jadyx → **View details**，将 **App type** 设置为 **Game**。App 模式可用内存远低于模拟器所需的 5120 MiB；若在 App 模式下启动，Jadyx 会显示提示。
3. 启动 Jadyx，在 **Settings > File manager** 中从 USB 文件夹或 ZIP 导入自己的密钥和固件；也可使用 [Jadyx Portal](#jadyx-portal)：选择 **Jadyx Portal > Start portal**，然后在同一网络的 PC 或手机上打开显示的地址并输入代码。
4. 从 USB 盘或外部文件夹添加自己的游戏，通过 Jadyx Portal 发送，或使用 Device Portal 文件浏览器复制到 `LocalState\games`。

<a id="updating-jadyx"></a>
### 更新 Jadyx

Jadyx 每次打开时都会检查新版本，并在游戏库中通知你；**Settings > System > Updates** 可查看版本说明并选择 Stable 或 Preview 通道。安装包可暂停和续传；提供前会通过签名清单及 SHA-256 校验。

Series 开发者模式中的应用无法自行替换：Device Portal 以一个用户注册应用，而应用以另一个用户运行，且应用无法访问 Device Portal。因此安装过程需要引导：在手机或 PC 上打开 Jadyx Portal，它会在另一个浏览器标签页中将已验证安装包交给 Device Portal。之后重新打开 Jadyx，即可确认新版本。PC 上的更新则可自行安装。

手动更新时，直接将新安装包覆盖安装在旧版本上。不要先卸载：卸载会删除应用中保存的密钥、固件、存档和游戏。若要单独备份游戏存档，请先通过 Portal 下载（参见[存档](#saves)）。

如果操作失败，`LocalState\jadyx\log` 中的 `jadyx_diag.txt` 和 `jadyx_log.txt` 会记录详情。可在 [Discord](https://discord.gg/3BhyyXGxpd) 获取帮助并报告兼容性；bug 请提交至 [GitHub Issues](https://github.com/JulianDr14/jadyx/issues/new/choose)。诊断开关列于 [docs/xbox/xbox_deploy.md](docs/xbox/xbox_deploy.md)。

<a id="building"></a>
## 构建

需要 Windows、安装 UWP 工作负载的 Visual Studio 2022，以及 Windows SDK。请从 PowerShell 或 `cmd` 运行，不要从 Git Bash 运行。

```powershell
# 构建 Mesa 的 spirv_to_dxil；首次构建以及 tools\xbox\mesa 有改动时执行
powershell -ExecutionPolicy Bypass -File tools\xbox\build-spirv-to-dxil.ps1

# 配置并构建应用
tools\xbox\build-env.bat cmake --preset uwp-x64
tools\xbox\build-env.bat cmake --build --preset uwp-x64 --target jadyx

# 为主机打包（build-uwp\package\jadyx.appx）
powershell -ExecutionPolicy Bypass -File tools\xbox\package-appx.ps1 -Library

# 或者在这台 PC 上构建、注册并启动
powershell -ExecutionPolicy Bypass -File tools\xbox\local-run.ps1 -Library
```

完整说明见 [docs/xbox/uwp_build.md](docs/xbox/uwp_build.md) 和
[docs/xbox/xbox_deploy.md](docs/xbox/xbox_deploy.md)。

<a id="documentation"></a>
## 文档

移植项目的文档位于 [docs/xbox/](docs/xbox/README.md)（西班牙语），内容涵盖 D3D12 后端设计、着色器流程、性能测量、内存、音频、前端和主机测试日志，也记录遇到的问题及其原因。

<a id="acknowledgements"></a>
## 致谢

本 fork 建立在许多项目和贡献者的工作之上：

- [Eden](https://git.eden-emu.dev/eden-emu/eden)：模拟器本身。本 fork 通过 GitHub 镜像 [eden-emulator/mirror](https://github.com/eden-emulator/mirror) 跟进 Eden。
- [juanresendiz813/eden-xbox](https://github.com/juanresendiz813/eden-xbox)：本 fork 最初基于其 UWP 移植基础。
- [Mesa](https://gitlab.freedesktop.org/mesa/mesa)：提供 `spirv_to_dxil` 及着色器转换所需的 NIR pass。
- [AMD FidelityFX FSR 1](https://github.com/GPUOpen-Effects/FidelityFX-FSR)：图像放大器，采用 MIT 许可证（`externals/FidelityFX-FSR/`）。
- Mesa 携带的 Microsoft D3D11 参考曲面细分器，采用 MIT 许可证：模拟曲面细分的基础。
- [@dramon8945](https://www.instagram.com/dramon8945/)：Jadyx 标志、磁贴和启动画面（`dist/uwp/Assets/`）。
- Rasmus Andersson 的 [Inter](https://rsms.me/inter/) 字体，采用 SIL Open Font License 1.1（`dist/uwp/Assets/Fonts/`）。
- [Kenney 的 Input Prompts](https://kenney.nl/assets/input-prompts)：手柄和键盘按键图标，采用 CC0（`dist/uwp/Assets/InputPrompts/`）。
- sthetix 的 [nx-cheats-db](https://github.com/sthetix/nx-cheats-db)、[GameBanana](https://gamebanana.com/)、CNX 索引，以及创作相关 Cheats 和 Mods 的作者。
- yuzu、Ryujinx、Sudachi、Citron、Torzu、Suyu、Ryubing，以及 Eden 所继承项目中的所有贡献者。

Jadyx 是独立 fork，与 Eden 项目、Nintendo 或 Microsoft 均无隶属关系，也未获其认可。请勿将本 fork 的问题报告给 Eden。

<a id="legal"></a>
## 法律声明

- Jadyx 不包含任何 Nintendo 代码、密钥、固件、游戏或游戏素材，也不会说明如何获取这些内容。它只运行你从自己拥有的硬件中自行导出的软件。
- 本仓库中的截图使用虚构占位游戏和原创美术，不含任天堂图片或游戏素材。
- 本项目不支持盗版。涉及盗版游戏、密钥或固件的 issue、pull request 或消息（包括请求或提供相关内容）都会被关闭且不予回复。
- Nintendo Switch 是 Nintendo 的商标。Xbox 和 Xbox Series X|S 是 Microsoft 的商标。提及这些名称仅用于描述本软件的用途，并不代表获得相关公司的认可。

<a id="license"></a>
## 许可证

与 Eden 一样，采用 GNU 通用公共许可证第 3 版或更高版本。详见 [LICENSE.txt](LICENSE.txt)。第三方代码继续遵循其自身许可证和声明。
