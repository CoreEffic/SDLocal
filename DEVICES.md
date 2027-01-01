# 设备与芯片支持说明

> 一句话：**任何 64 位（arm64）Android 8+ 手机都能装、能用 CPU 跑图；GPU 加速看 Vulkan；NPU 加速只支持高通骁龙 HTP v75，其中拿到手实测并专门调过的只有骁龙 8 Gen 3（一加 Ace 5 / PKG110）。**

## 1. 支持矩阵

| 芯片 / 平台 | CPU 推理<br>（sd.cpp + q4_K） | GPU 推理<br>（sd.cpp Vulkan） | NPU 推理<br>（QNN / HTP） | 状态 |
|---|:---:|:---:|:---:|---|
| **骁龙 8 Gen 3（SM8650）**<br>一加 Ace 5 / PKG110 | ✅ | ✅ Adreno 750 | ✅ HTP **v75** | **实测 + 深度优化** |
| 骁龙 8s Gen 3 等同代 HTP v75 机型 | ✅ | ✅ 理论可用 | ⚠️ 同代理论可用，需重编 QNN 模型，未测 | 理论支持 |
| 骁龙 8 Gen 2（HTP v73）、8 Elite（v79）等其它代 | ✅ | ✅ 理论可用 | ❌ 当前 APK 只带 v75 skel，需替换 + 重编 NPU 模型 | 不支持 NPU |
| 骁龙 7 系 / 6 系 | ✅ | ⚠️ 未测 | ❌ | 未测 |
| 联发科天玑（APU / Mali、Immortalis） | ✅ | ⚠️ Vulkan 未测 | ❌ 无 QNN（高通私有栈） | 未测 |
| 三星 Exynos | ✅ | ⚠️ 未测 | ❌ | 未测 |
| Google Tensor（TPU） | ✅ | ⚠️ 未测 | ❌ | 未测 |
| 华为麒麟（NPU） | ✅ | ⚠️ 未测 | ❌ | 未测 |
| 32 位设备 / x86 设备 | ❌ | ❌ | ❌ | APK 只打 `arm64-v8a` |

图例：✅ 可用 ｜ ⚠️ 理论上可用、未实测（有风险）｜ ❌ 不支持

## 2. 三层分别是什么

**CPU 层（最通用）**
- stable-diffusion.cpp + ggml 的 aarch64 CPU 后端，支持 `.safetensors` / `.gguf`。
- 「省内存」开到 1/2 会走 CPU + 现场 q4_K 量化：内存最省、速度最慢。
  真机实测（8 Gen 3）：SDXL 512×512 约 **3 分钟 / 步**。
- 任何 arm64 手机都能走这一层；不在支持列表里的机型，就是这一层的速度。

**GPU 层（看 Vulkan）**
- ggml 的 Vulkan 后端，需要设备有可用的 Vulkan 驱动（Adreno / Mali / Immortalis / Xclipse 都带 Vulkan）。
- 只在 **Adreno 750（8 Gen 3）** 上实测过；Mali 系（天玑 / Exynos / Tensor）**没有测过**，ggml-vulkan 的 shader / 扩展兼容性可能出问题。
- 兜底机制：模型 > 5 GB 或「省内存」开大档时自动改走 CPU + q4_K，避免 Vulkan device lost。

**NPU 层（只有高通）**
- QNN / HTP（Hexagon Tensor Processor）：UNet + VAE 跑在 NPU 上，文本编码器走 ONNX Runtime（CPU）。
- APK 里打包的是 **HTP v75** 的 `libQnnHtpV75Stub.so` / `libQnnHtpV75Skel.so`（v75 = 骁龙 8 Gen 3 / 8s Gen 3 这一代）。
- **NPU 流水线模型（QNN context `.bin`）是编译时绑定芯片架构的**，不能跨代复用：换骁龙代次需要换对应 skel 库 + 用对应工具链重新编译模型。
- 联发科 APU、Exynos NPU、Tensor TPU、麒麟 NPU 都**不在支持范围**（QNN 是高通私有栈）。
- 真机实测（8 Gen 3 + SSD-1B 流水线）：**4 步约 30 秒**出图。

## 3. 「深度优化 8 Gen 3（一加 Ace 5）」具体做了什么

- **内存**：按 16 GB LPDDR5X + 10 GB zram 的机器调过「腾内存」（实测可用内存 4.8 GB → 7.6 GB 级别）、省内存三档与自动判定阈值（模型 > 5 GB → CPU + q4_K）。
- **Vulkan 防掉驱动**：SDXL 6.9 GB 在 Vulkan 下会 device lost，所以大模型自动降 CPU；小模型/NPU 仍可吃 GPU。
- **NPU 全链路**：把 HTP v75 的 skel/stub、QNN 库和所需供应商库一起打进 APK，模型目录自动识别为「骁龙 NPU 流水线」。
- **UI**：按 1264×2780 / density 560 适配；工作流画布支持双指缩放（0.25×–3×）与自动 fit。
- **性能可见**：每步耗时 / it/s、生成记录、性能曲线、NPU 每步预览图。

## 4. 自己怎么确认 / 提要求

- 看你手机的 SoC：
  ```bash
  getprop ro.soc.model      # 例：SM8650 = 骁龙 8 Gen 3
  getprop ro.board.platform # 例：pineapple（8 Gen 3）、kalama（8 Gen 2）、taro（8 Gen 1）
  ```
  `SM8650` → 全功能；其它型号 → 用 CPU /（可能）Vulkan。
- 想要别的芯片支持 NPU：需要该平台的 NPU 工具链与对应编译好的模型，当前的 0.5.x 做不到；CPU/Vulkan 路径不受影响。
- 内存建议：**16 GB 体验最好**；12 GB 能跑小模型 / NPU 流水线；8 GB 只建议小模型。
