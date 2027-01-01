## SDLocal 0.6.2

下载弹窗修好 + 离线量化（模型提前量化成 gguf，加载时不用现场量化）。

### 新增 / 改动
- **下载详情弹窗重做布局**：标题 + 说明 + 可滚动勾选列表 + **底部固定按钮栏**（`下载选中` / `找同家族底模` / `关闭`），弹窗定 92% 屏宽 × 80% 屏高。修 0.6.0 的 bug：仓库里权重文件多时（比如 krea-2-turbo-mflux-q8 有 8 个），弹窗被内容撑满整屏，底部的「下载选中」被挤出屏幕，看不到也点不到
- **离线量化**：模型库里点底模 → 「量化为 q4_K」，读原 safetensors 另存一份 `<名字>.q4_K.gguf`（先出确认框：输出名 / 预估体积 / 空间预检；完成后提示耗时与大小，失败自动删半成品）
- **生成时优先用 gguf**：同目录有 q4_K gguf 就自动换成它，自动装配摘要里注明「用 q4_K 量化版」；`ctxExtraFor` 遇到 gguf 就不再传 `wtype=q4_K`（不再每次加载现场量化）
- 已经是 GGUF / LoRA / VAE / 文本编码器的文件不会被重复量化，模型库里直接写明原因
- **引擎侧（Rust）**：新增 `convert` / `str_to_sd_type` FFI 和 `Native.sdQuantize`（带日志回传，和出图互斥），把 `loras=路径@倍率` 一并接进 sd.cpp 的版本也在这两个包里
- 自检入口新增：`am start -n dev.sdlocal/.MainActivity --ez selftest true --es mode quant --es path <权重>`

### 已知未完成
- 离线量化的正向路径（fp16/bf16 底模 → 转成功 → 用 gguf 出图）还没实测：测试机上目前只有一个 INT8 的 Qwen-Image 底模（i8 张量没法反量化，convert 会直接报错返回）和一个 Krea-2 LoRA
- 多生态（Qwen-Image / Krea-2）真机出图仍在等配套的文本编码器 + VAE
- 骁龙 NPU 流水线仍不支持图生图

**校验**：`dev.sdlocal`，versionCode 24，versionName 0.6.2，v2/v3 签名。

> 说明：本项目由 DeepSeek（AI）编写，写得不是很好。
