<img src="icon-512.png" width="120" align="right" alt="SDLocal icon">

# SDLocal · 手机端侧生成工作台

**在手机上把「找模型 → 下载 → 跑图 → 调工作流」做完的工具。** 不连云端、不接 LLM，推理全在手机本地跑。

Android 8+（arm64-v8a）· 面向骁龙 8 Gen 3 这类大内存机器 · 包名 `dev.sdlocal`

---

## ⚠️ 先说清楚两件事

1. **源码不公开。** 这个仓库只放 APK 安装包、图标、截图和说明文档；源码是私人项目的一部分，不对外发布，也请不要找我要。
2. **代码是 DeepSeek 写的，写得不是很好。** 需求、方案、验收和真机调试是我（作者）做的，具体代码主要由 DeepSeek 生成/改写。所以：能跑、能用，但结构粗糙、命名随性、没有单元测试、边界情况照顾得不细。能用一天算一天，遇到问题欢迎提 issue，但不保证修得快。

---

## 最大特点

**把「类 ComfyUI 的节点工作流」搬到了手机上** —— 不是网页壳、不是云服务，全部在本机算：

- 自绘画布：双指缩放 / 平移、拖节点、点节点改参数、长按删除、拖端口连线
- **端口单连接**：每个口只接一条线（模型输出接新采样器自动断旧线），避免乱连
- **模型串联**：采样器 A 的 `IMAGE` 接采样器 B 的 `IMG`，先跑 A 再把它当 B 的初始图 → 多模型串联 / 图生图
- **模块化节点注册表**：模块 → 节点类型两级注册，画布按钮 / 端口 / 参数表单 / 运行解析全跟着注册表走（已有「核心」「图像」两个模块，模型卡片还会标注生态：sd.cpp / GGUF / 骁龙 NPU 流水线）

围绕它配套的另几个特点：
**三源模型排行 → 8 路分段下载（断点续传 + sha256）→ 本地推理（sd.cpp Vulkan/CPU + 骁龙 NPU）→ 记录 / 性能曲线**，一条龙，不跳出 App。

## 功能

### 发现
- 三个模型源：**hf-mirror**（HuggingFace 镜像）、**ModelScope**、**Civitai**（直连经常不通，需要自己配代理）
- 排序：下载量 / 热度 / 最新 / 评分 / 体积，标出「服务端排序」还是「本地重排」
- 只筛图像/视频生成类模型，列表里直接看下载量、收藏、体积、发布时间

### 下载
- **8 路分段并发 + 断点续传 + sha256 校验**，前台上传服务带通知栏进度
- 卡片按钮规则（防误触）：下载中只显示「暂停」→ 暂停后变成「继续」+「删除」→ 删除要二次确认（会删分片，不能续传）
- 暂停 = 分片保留，下次点继续从断点接着下
- 下载/校验完成后自动进模型库

### 端侧推理
- **stable-diffusion.cpp 路线**：`.safetensors` / `.gguf` 权重；Vulkan 优先，内存紧或模型 >5 GB 自动降级到 CPU + q4_K
- **骁龙 NPU 流水线（QNN / HTP）**：SSD-1B 这类模型，4 步出图（真机约 30 秒）
- **省内存三档**：关 / 开（关预取 + 用完就丢 + 大模型走 CPU q4_K）/ 极限（一律 CPU + q4_K）
- 生成记录（提示词、模型、尺寸、步数、耗时）和性能曲线

### 工作流（类 ComfyUI）
- 自绘画布：**双指缩放（0.25×–3×）、两指/空白拖动平移、拖节点、点节点改参数、长按删除、从绿点拖到蓝点连线、点已连蓝点断开**
- **每个端口只能接一条线**（模型输出接了一个采样器，改接另一个会自动断旧的）
- **模型串联**：采样器的 `IMG` 输入接上一级采样器/缩放图像的 `IMAGE`，运行时先跑上游，把输出当下一级的初始图（图生图），下游自动沿用上游尺寸
- **模块化注册表**：节点类型由 `模块 → 类型` 注册表驱动，画布按钮 / 端口 / 参数表单 / 运行解析全自动跟着走
  - 核心模块：模型 · 提示词 · 反向提示词 · 采样器（宽高/步数/CFG/种子/线程/图生图强度）· 保存输出
  - 图像模块：缩放图像（纯位图处理，和模型生态无关）
  - 模型卡片上会标注生态：`sd.cpp · safetensors` / `sd.cpp · GGUF` / `骁龙 NPU 流水线`

## 安装

1. 到 [Releases](../../releases) 下载 `SDLocal-x.y.z.apk`
2. 允许「安装未知来源应用」后安装
3. 需要权限：网络（下载）、通知（前台服务进度）

大模型很吃内存和存储：16 GB 机器能跑 SDXL 级别，但 CPU 上极慢；建议先拿 1–2 GB 的小模型或 NPU 流水线试水。

## 截图

| 工作流画布（双模型串联） | NPU 出品（SSD-1B，4 步） |
|---|---|
| <img src="shot-workflow.jpg" width="260"> | <img src="shot-npu-cat.png" width="260"> |

## 芯片 / 设备支持（摘要）

- **任何 arm64 Android 8+** 都能用 —— CPU 路径（sd.cpp + q4_K），慢但能出图
- **GPU 加速** 看 Vulkan（Adreno / Mali / Immortalis / Xclipse 理论可用，只在 Adreno 750 实测过）
- **NPU 加速** 只支持**高通骁龙 HTP v75**（骁龙 8 Gen 3 / 8s Gen 3 这一代）；APK 里只带了 v75 的 skel，且 NPU 模型（QNN context）绑定芯片，换代数/换厂商要重编
- **目前深度优化并实测的机型**：**骁龙 8 Gen 3（一加 Ace 5 / PKG110）** —— 内存档位、Vulkan 防掉驱动、NPU 流水线、1264×2780 的 UI 都是按这台机器调的
- 天玑 APU / Exynos NPU / Tensor TPU / 麒麟 NPU：**不支持**（QNN 是高通私有栈）
- 32 位 / x86：不支持（APK 只有 `arm64-v8a`）

完整矩阵与自查方法见 **[DEVICES.md](DEVICES.md)**。

## 已知限制（作者自己列的）

- SDXL 全量权重（6.9 GB）在 Vulkan 下容易 device lost，会自动降级到 CPU + q4_K：512×512 约 **3 分钟/步**。想快就用 NPU 流水线或小模型。
- 骁龙 NPU 流水线**不支持图生图**，接了 `IMG` 会明确报错。
- Krea-2 / Qwen-Image 这类模型需要配套的文本编码器 + VAE，App 还没把它们传进引擎，会报 `cannot load component`（报错文案不够准，后续修）。
- 没有单元测试；真机验收靠内置自检入口：
  ```bash
  am start -n dev.sdlocal/.MainActivity --ez selftest true --es mode rank   # 排行
  am start -n dev.sdlocal/.MainActivity --ez selftest true --es mode npu    # NPU 出图
  am start -n dev.sdlocal/.MainActivity --ez selftest true --es mode sdxl --ei steps 4 --ei side 512
  ```
- UI 是纯代码拼的 View（没用 Compose），没有深色/浅色切换，只有深色。
- Civitai 源在国内网络下基本直连不通。

## 版本

- **0.5.2**（versionCode 20）— 新图标（节点图）；工作流画布缩放、端口单连接、模型串联（图生图）、模块化注册表
- **0.5.0 / 0.5.1**（18 / 19）— 工作流模式第一期（节点画布 + 运行）
- **0.4.12 / 0.4.13**（16 / 17）— 下载卡片交互：移除按钮、暂停/继续/删除三分支 + 删除二次确认
- **0.4.0 – 0.4.11** — 多源排行、8 路分段下载、模型库、sd.cpp 引擎、QNN/HTP NPU 流水线、省内存档位、性能曲线

## 致谢

- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) / [ggml](https://github.com/ggml-org/ggml)（sd.cpp 引擎）
- 高通 QNN / ONNX Runtime（NPU 流水线）
- 以及 DeepSeek（写了这些代码，虽然写得不是很好）

## License

仅发布编译产物。APK 可自由下载、个人使用；**源代码未公开，保留所有权利**。详见 [LICENSE](LICENSE)。
