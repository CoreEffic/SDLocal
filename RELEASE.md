## SDLocal 0.6.3

修「模型角色判错」：QNN 交付里的 reader gguf 和作者自定义的 .bin 不再被当成底模。

### 修复
- **GGUF 头探针**（只读文件头，不读 4 GB 权重本体）：读 `general.architecture` 和前 24 个张量名 —— `qwen35` / `llama` / `gemma` 这类 LLM/Reader 权重归为「文本编码器」；带 `double_blocks` / `single_blocks` / `transformer_blocks` / `input_blocks` 等扩散张量特征的（或 `qwen_image` / `flux` / `sd*` 架构）才当底模。生成页「选择模型」不再列出文本编码器
- **`.bin` 不再算底模**：下载详情里标「非 sd.cpp 权重（作者自定义 / QNN 分片数据），本 App 生成用不到，建议不勾」；默认主文件选择（`pickPrimary`）也会跳过它们
- **下载详情弹窗**：HF 仓库会顺手查 `gguf.architecture`，是 LLM 系就在顶部挂提示（sd.cpp 不能拿它当底模出图）并不默认勾选该 gguf（之前默认勾最大的权重，误下了 4.47 GB 的 QNN reader gguf，生成时报「引擎认不出这个模型家族」）
- 构建脚本路径统一成 `/sdcard`（适配当前 proot 环境）

### 已知未完成
- 离线量化的正向路径（fp16/bf16 底模 → q4_K gguf → 出图）还没实测
- 多生态（Qwen-Image / Krea-2）真机出图仍在等配套的文本编码器 + VAE
- 骁龙 NPU 流水线不支持图生图

**校验**：`dev.sdlocal`，versionCode 25，versionName 0.6.3，v2/v3 签名。

> 说明：本项目由 DeepSeek（AI）编写，写得不是很好。
